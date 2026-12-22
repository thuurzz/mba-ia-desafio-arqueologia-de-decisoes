# ADR-002: Isolamento de clínicas por schema no banco (multi-tenancy)

* Status: superseded
* Date: 2019-04-02

## Contexto

O sistema guarda dados de saúde de pacientes (dados sensíveis pela LGPD). No kickoff, Helena trouxe a orientação do advogado da empresa: os dados de cada clínica devem ficar isolados uns dos outros da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`), cada um com as mesmas tabelas (escolhida).
2. **Banco único com uma coluna `clinica_id` em cada tabela**, filtrando nas consultas — descartada pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica ganha seu próprio schema no mesmo banco PostgreSQL. O schema `public` guarda só o que é comum (tabela `tenants` e `users`); cada clínica tem um schema `clinica_<slug>` com as tabelas do dia a dia. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição (middleware `DefinirSchemaTenant`, depois renomeado para `IdentificarTenant`). Migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`.

## Consequências

### Positivas

- Isolamento forte entre clínicas: uma consulta esquecida não enxerga outra clínica.
- Atende a orientação da LGPD (via advogado) desde o início.

### Negativas

- Toda migration de tabela de clínica precisa rodar schema a schema; o tempo cresce com o número de clínicas.
- Estado misto durante deploy (parte das clínicas no schema novo, parte no antigo).

## Evidências

- Commit `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08, "schema por clinica: migrations da clinica separadas e search_path no middleware").
- Commit `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10, "comando tenants:migrate").
- Arquivo: `app/Http/Middleware/DefinirSchemaTenant.php` (presente no histórico; renomeado para `IdentificarTenant` em 2022).
- Arquivo: `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 3 da pauta) e `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").

## Relações

- **superseded by** [ADR-011](ADR-011-unificacao-multi-tenancy.md).

## Needs Input

Nenhum. O motivo (LGPD/advogado) e a alternativa descartada estão registrados na ata.
