# ADR-011: Unificação do multi-tenancy — schema único com `tenant_id` e escopo global

* Status: accepted
* Date: 2022-05-20

## Contexto

O deploy de 12/04/2022 (release 2.14, campo `convenio`) levou 5h30 porque o `tenants:migrate` precisou passar pelos 380 schemas, um a um, criando coluna e índice em tabela grande. Durante esse intervalo, clínicas conviveram com código novo e schema ainda não migrado, recebendo erro 500. O postmortem apontou a ação "avaliar o modelo de multi-tenancy", e a reunião de 20/05/2022 cumpriu essa ação.

## Opções consideradas

1. **(a) Manter schema por clínica, migrando em paralelo** — descartada: só reduz o tempo, não muda a natureza do problema (tempo continua crescendo com o número de clínicas; estado misto permanece; índices em paralelo podem derrubar o banco).
2. **(b) Um banco por clínica** — descartada: piora a migração (380 bancos) e complica custo e gestão de conexões.
3. **(c) Schema único com Row Level Security (RLS)** — descartada: conflita com o pool de conexões (risco de herdar a variável de sessão da requisição anterior e vazar dados entre clínicas) e o time não dominava RLS.
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id`. Uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. Um middleware (`IdentificarTenant`) identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant da requisição; os jobs carregam o `tenant_id` no payload. O `tenants:migrate` deixa de existir — volta a ser `php artisan migrate`. A unificação só começa depois da criptografia de campos (ADR-010) em produção.

## Consequências

### Positivas

- Migration roda uma única vez, independente do número de clínicas; deploy sem estado misto.
- Menos conexões e metadados (efeito colateral, não foi o motivo da escolha).

### Negativas

- A separação física deixa de existir: uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação: testes de isolamento entre clínicas e revisão obrigatória desses usos.

## Evidências

- Commit `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07, "feat: escopo global de tenant nos models").
- Commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09, "feat: tabelas da clínica no schema public com tenant_id").
- Commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28, "refactor: remove schema por clínica").
- Arquivo: `app/Tenancy/BelongsToTenant.php`.
- Arquivo: `app/Tenancy/TenantScope.php`.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` (opções avaliadas e escolha) e `docs/postmortems/2022-04-12-deploy-travado.md`.

## Divergência entre fontes

As fontes divergem sobre o **motivo** da unificação. A ata de 20/05/2022 registra explicitamente que a economia de RDS foi "efeito colateral" e **não** o motivo ("Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"). Já o canal `#geral` (`contexto/slack/geral.md`, 2023-10-17) traz a Helena afirmando que "a unificação do banco foi pra economizar no RDS", com o Thiago confirmando que "a conta caiu bastante depois disso".

Adotei a **ata**: é o registro contemporâneo da própria reunião de decisão e é explícita sobre o motivo (o deploy), enquanto a fala do `#geral` é uma leitura retrospectiva feita um ano depois, em contexto de apresentação comercial ao conselho.

## Relações

- **supersedes** [ADR-002](ADR-002-isolamento-por-schema.md).
- **depends on** [ADR-010](ADR-010-criptografia-campos.md).

## Needs Input

Nenhum.
