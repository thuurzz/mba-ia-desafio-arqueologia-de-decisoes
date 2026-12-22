# ADRs da Horalis

Porta de entrada para as decisões arquiteturais reconstruídas da Horalis (2019–2025). Cada ADR foi reconstruída a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. O que as fontes não respondem fica marcado como **Needs Input** — nunca preenchido com palpite.

## Linha do tempo

| # | Título | Status | Data |
|---|--------|--------|------|
| [001](ADR-001-monolito-laravel-blade.md) | Monólito em Laravel com telas em Blade | Accepted | 2019-04-02 |
| [002](ADR-002-isolamento-por-schema.md) | Isolamento de clínicas por schema no banco | Superseded | 2019-04-02 |
| [003](ADR-003-lembrete-email-sincrono.md) | Lembrete síncrono por e-mail | Superseded | 2019-06-04 |
| [004](ADR-004-fila-redis-lembretes.md) | Lembretes assíncronos em fila Redis | Accepted | 2020-02-12 |
| [005](ADR-005-canal-lembrete-sms.md) | Abstração `CanalLembrete` + SMS (Twilio) | Accepted | 2020-03-10 |
| [006](ADR-006-api-rest-v1-sanctum.md) | API REST `/api/v1` + Sanctum | Accepted | 2021-02-17 |
| [007](ADR-007-migracao-aws.md) | Migração da VPS para a AWS | Accepted | 2021-06-07 |
| [008](ADR-008-anexos-no-s3.md) | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 |
| [009](ADR-009-sessoes-no-redis.md) | Sessões no Redis | Accepted | 2021-08-10 |
| [010](ADR-010-criptografia-campos.md) | Criptografia de CPF e notas clínicas | Accepted | 2022-05-04 |
| [011](ADR-011-unificacao-multi-tenancy.md) | Unificação do multi-tenancy (`tenant_id`) | Accepted | 2022-05-20 |
| [012](ADR-012-meilisearch-rejeitado.md) | Busca com Scout + Meilisearch | Rejected | 2023-06-06 |
| [013](ADR-013-whatsapp-cloud-api.md) | WhatsApp como canal principal | Accepted | 2023-09-12 |

## Grafo de relações

```mermaid
graph LR
    ADR-004[ADR-004<br/>Fila Redis] --supersedes--> ADR-003[ADR-003<br/>E-mail síncrono]
    ADR-011[ADR-011<br/>Unificação tenancy] --supersedes--> ADR-002[ADR-002<br/>Schema por clínica]
    ADR-013[ADR-013<br/>WhatsApp] --amends--> ADR-005[ADR-005<br/>Canal SMS]
    ADR-005 --relates to--> ADR-004
    ADR-008[ADR-008<br/>Anexos S3] --relates to--> ADR-009[ADR-009<br/>Sessões Redis]
    ADR-011 --depends on--> ADR-010[ADR-010<br/>Criptografia]
```

## Candidatos avaliados que não viraram ADR

A regra dos **3 Es** (uma decisão só vira ADR se for **estrutural**, **evidente** e **estável**) tirou estes casos do conjunto:

1. **Troca do php-cs-fixer pelo Pint** — `d1794073071cb7cb398a449f7e4a3a5e6151d563` (2023-01-10). Não é *estrutural* (formatação de código, não muda arquitetura) nem *evidente* (não altera a forma do sistema). Ferramenta de estilo → fora.
2. **Teleconsulta (link no agendamento)** — `e28ebbc665b65eb0f4cfe5e8f29e5e7072f618d7` (2020-03-24). *Feature* de produto (videochamada na pandemia), não uma decisão arquitetural estrutural → fora.
3. **Lista de espera** — `7af58abf012b8f26dfcfed9a7c6414b28f8928ed` (2023-08-08). *Feature* de produto → fora.
4. **Relatório de faltas** — `da7e7f6b427953a6e06ebde96380d3af810e8373` (2024-02-06). *Feature* (comando de relatório), não decisão de arquitetura → fora.
5. **Upgrades de versão (Laravel 6/8/9/10, PHP 7.4→8.2)** — `5f57d55eba6cef474fddde79203bc89281db14dc`, `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb`, `9cae2ef4e8387d16f0e50feafec4517f8c7656e8`, `40d1dc920a67d06ba275319ba5a08b52ea31e078`. Não é *evidente*: mantém a mesma arquitetura, é rotina de manutenção de dependências → fora.
6. **Sentry (observabilidade)** — `2bc64ae064287f55df5d36950b667cfa4c472758` (2019-09-10). Adoção de uma *ferramenta* de observabilidade, não uma decisão estrutural sobre a forma do sistema → fora.
7. **PostgreSQL como banco** — absorvido pelo [ADR-001](ADR-001-monolito-laravel-blade.md): a ata registra apenas "o Rafael já deixou configurado", sem discussão de alternativas, portanto sem decisão própria documentada → fora.
