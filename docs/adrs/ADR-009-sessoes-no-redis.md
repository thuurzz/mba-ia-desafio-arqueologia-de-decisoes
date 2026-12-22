# ADR-009: Sessões no Redis (em vez de arquivo local)

* Status: accepted
* Date: 2021-08-10

## Contexto

Na mesma ocasião do "anexo sumido" (segunda instância atrás do balanceador, em agosto de 2021), houve relato de gente sendo deslogada do nada. A causa: a sessão também ficava em arquivo local (`storage/framework/sessions`), então trocar de instância perdia a sessão.

## Opções consideradas

1. **Sessão no Redis** (escolhida) — o Redis já existia no ElastiCache.
2. Manter sessão em arquivo — insustentável com duas instâncias.

## Decisão

A sessão passa para o Redis (`SESSION_DRIVER=redis`), usando a conexão que já existia. A mudança é apenas de driver; o restante do fluxo de autenticação continua igual.

## Consequências

### Positivas

- Sessão compartilhada entre instâncias; fim das deslogagens ao alternar instância.

### Negativas

- Sessões agora dependem da disponibilidade do Redis.

## Evidências

- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17, "feat: sessões no redis").
- Arquivo: `config/session.php` (`SESSION_DRIVER=redis`).
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10, "a sessão vai pro Redis, que a gente já tem no ElastiCache"; "sessão é só SESSION_DRIVER=redis").

## Relações

- **relates to** [ADR-008](ADR-008-anexos-no-s3.md) (mesmo gatilho: segunda instância atrás do balanceador).

## Needs Input

Nenhum.
