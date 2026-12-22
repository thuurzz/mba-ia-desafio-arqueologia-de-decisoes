# HLD — Horalis (estado atual)

> Retrato da arquitetura **como ela está no HEAD do repositório**, conferido no código. Quando uma escolha tem ADR vigente, o link aparece no texto.

## 1. Objetivo técnico

O Horalis é um SaaS de agendamento para clínicas pequenas e médias. Oferece, para cada clínica (tenant): agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento de consultas, lembretes automáticos ao paciente e relatório de faltas. A recepção e os profissionais usam um painel web; os pacientes usam um aplicativo móvel que consome a API. Os dados de cada clínica são isolados dos demais por tenancy em nível de aplicação.

## 2. Arquitetura geral

Monólito em PHP 8.2 com Laravel 10, servido por nginx + PHP-FPM. O mesmo processo atende duas interfaces:

- **Painel web** renderizado no servidor em Blade (`routes/web.php`), para a recepção e os profissionais.
- **API REST versionada** `/api/v1` (`routes/api.php`), para o app do paciente ([ADR-006](adrs/ADR-006-api-rest-v1-sanctum.md)).

Não há front-end separado nem build de JavaScript: as telas são views Blade e o visual vem de `public/css/painel.css` ([ADR-001](adrs/ADR-001-monolito-laravel-blade.md)).

O estado é externalizado em serviços compartilhados para suportar múltiplas instâncias: **S3** para anexos ([ADR-008](adrs/ADR-008-anexos-no-s3.md)) e **Redis** para fila, sessões e cache ([ADR-004](adrs/ADR-004-fila-redis-lembretes.md), [ADR-009](adrs/ADR-009-sessoes-no-redis.md)). O banco é **PostgreSQL** (schema único com `tenant_id`, [ADR-011](adrs/ADR-011-unificacao-multi-tenancy.md)).

## 3. Componentes

| Componente | Responsabilidade | Tecnologia |
|------------|------------------|------------|
| **Aplicação** (nginx + PHP-FPM) | Serve o painel Blade e a API; aplica a lógica de negócio | Laravel 10, PHP 8.2 |
| **Worker** | Consome a fila de lembretes (`EnviarLembreteAgendamento`) e envia via canal configurado | `php artisan queue:work redis` |
| **Scheduler** | Agenda e dispara o comando `lembretes:enfileirar` a cada 10 min | `php artisan schedule:work` |
| **PostgreSQL** | Persistência relacional (tabelas com `tenant_id`) | Postgres 16 (dev) / RDS (prod) |
| **Redis** | Fila `notificacoes,default`, sessões e cache | Redis 7 (dev) / ElastiCache (prod) |
| **S3** | Armazenamento de anexos, com URL pré-assinada | AWS S3 (dev: s3mock) |
| **Sentry** | Coleta e agrupamento de erros | Sentry (SDK `sentry-laravel`) |

## 4. Fluxo de requisição

**Painel (Blade):** `navegador → nginx → PHP-FPM (Laravel) → PostgreSQL/Redis/S3`. O middleware `tenant` (`IdentificarTenant`) resolve a clínica do usuário autenticado e define o tenant da requisição; os models com a trait `BelongsToTenant` aplicam o escopo global que filtra por `tenant_id`.

**API do paciente:** `app → nginx → /api/v1/*`. Autenticação por token Sanctum (`auth:sanctum`), depois o middleware `tenant` identifica a clínica pelo dono do token. Endpoints: `POST /auth/token`, `GET /horarios`, `GET/POST /agendamentos`, `DELETE /agendamentos/{id}`.

**Lembretes (assíncrono):** o `scheduler` roda `lembretes:enfileirar` a cada 10 min, que seleciona os agendamentos das próximas 24 h ainda sem lembrete e despacha um job `EnviarLembreteAgendamento` na fila `notificacoes`. O `worker` consome a fila e envia pelo canal principal (WhatsApp Cloud API) com fallback para SMS (Twilio) via `CanalComFallback` ([ADR-013](adrs/ADR-013-whatsapp-cloud-api.md), [ADR-005](adrs/ADR-005-canal-lembrete-sms.md)).

**Anexos:** upload no painel grava no S3 (`Storage::disk('s3')`); o download gera URL pré-assinada com validade de 10 min (`ArmazenamentoAnexos::urlTemporaria`), nunca expondo o arquivo publicamente.

## 5. Modelo de dados

Schema único no PostgreSQL. As tabelas de clínica carregam `tenant_id` e são acessadas sob escopo global (`BelongsToTenant` + `TenantScope`). Tabelas principais:

- `tenants`, `users` (login da equipe) — comuns a todas as clínicas.
- `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `agendamentos`, `pacientes`, `anexos`, `lista_espera` — com `tenant_id`.
- `personal_access_tokens` — tokens Sanctum do app do paciente.
- `failed_jobs` — jobs falhos.

Campos sensíveis com criptografia em nível de campo ([ADR-010](adrs/ADR-010-criptografia-campos.md)): `pacientes.cpf` (cast `encrypted`), `cpf_hash` (HMAC-SHA256 com chave própria, para busca) e `notas_clinicas` (cast `encrypted`).

## 6. Interfaces públicas

- **API HTTP** `/api/v1`: `POST /auth/token`, `GET /horarios`, `GET/POST /agendamentos`, `DELETE /agendamentos/{id}` (JSON, token Sanctum).
- **Painel web** (Blade): `/agenda`, `/agendamentos/*`, `/pacientes/*`, `/profissionais`, `/lista-espera`, `/anexos/{id}`.
- **Health check**: `GET /health` (retorna `{"status":"ok"}`), usado pelo balanceador.
- **Saída**: chamadas HTTP para a **Cloud API do WhatsApp** (lembretes) e para o **Twilio** (SMS de fallback).

## 7. Escalabilidade

- **Horizontal**: a aplicação roda em múltiplas instâncias atrás de um balanceador (prod: duas instâncias na AWS). O estado não fica em disco local — sessões e fila no Redis, anexos no S3 — o que permite alternar entre instâncias.
- **Fila**: o envio de lembretes é assíncrono e desacoplado do request; o worker escala independentemente.
- **Banco**: o modelo de migration única (sem `tenants:migrate` por schema) eliminou a janela de deploy que crescia com o número de clínicas ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy.md)).

## 8. Segurança

- **Isolamento entre tenants** por escopo global no ORM + middleware `tenant`; coberto por testes de isolamento entre clínicas. Uma consulta que fuja do escopo (SQL cru, `withoutGlobalScopes`, `DB::table`) exige revisão obrigatória.
- **Criptografia de dados sensíveis**: `cpf` e `notas_clinicas` criptografados em nível de campo; `cpf_hash` (HMAC) para busca sem reverter ao número; chave separada do banco ([ADR-010](adrs/ADR-010-criptografia-campos.md)).
- **Autenticação**: sessão para o painel (Redis); token Sanctum por dispositivo para o app do paciente, revogável ([ADR-006](adrs/ADR-006-api-rest-v1-sanctum.md)).
- **Anexos**: bucket S3 sem acesso público; download por URL pré-assinada com expiração ([ADR-008](adrs/ADR-008-anexos-no-s3.md)).

## 9. Observabilidade

- **Sentry**: captura de erros e exceções (SDK `sentry-laravel`, com agrupamento por mensagem — usado no incidente de 2022 para identificar a coluna faltante).
- **Logs**: `LOG_CHANNEL=stderr` (contêiner); eventos de mudança de status de agendamento registrados via listener (`RegistrarMudancaDeStatus`).
- **Health check**: `/health` para o balanceador.

## 10. Riscos

- **Escopo global de tenant** é uma proteção por convenção: SQL cru ou `withoutGlobalScopes` sem revisão pode vazar dados entre clínicas. A separação física (schema por clínica) deixou de existir na unificação ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy.md)).
- **Dependência de canais externos** (WhatsApp Cloud API e Twilio) para lembretes; falha/instabilidade do provedor degrada o envio (mitigado por fallback WhatsApp→SMS).
- **Chave de criptografia/HMAC** (`CPF_HASH_KEY`, chave do cast `encrypted`) é crítica: perda ou vazamento compromete os dados sensíveis.
- **Anexos dependem do S3**: indisponibilidade do S3 interrompe upload/download de documentos.
- **Motivo da migração para a AWS não documentado** — conhecimento operacional não registrado ([ADR-007](adrs/ADR-007-migracao-aws.md), Needs Input).
