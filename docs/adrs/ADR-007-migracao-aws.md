# ADR-007: Migração da infraestrutura da VPS para a AWS

* Status: accepted
* Date: 2021-06-07

## Contexto

Até meados de 2021 a produção rodava numa única VPS (nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com backup do provedor). Em junho de 2021 a migração para a AWS foi concluída: RDS (Postgres gerenciado), ElastiCache (Redis gerenciado), aplicação e worker rodando lá, e a VPS foi desligada no fim do mês.

## Opções consideradas

Não há registro nas fontes das alternativas consideradas.

## Decisão

Migrar a produção da VPS própria para a AWS (RDS para o banco, ElastiCache para Redis/fila/sessões, aplicação e worker em contêineres). A preparação aparece nos commits de maio/junho: configuração para rodar atrás de load balancer, scheduler em contêiner próprio, remoção do script de deploy da VPS e rota de health check.

## Consequências

### Positivas

- Infraestrutura gerenciada (banco e Redis) e suporte a múltiplas instâncias atrás de load balancer.

### Negativas

- Migração de um ambiente autogerenciado para serviços gerenciados, com mudança no modelo de operação.

## Evidências

- Commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11, "chore: configuração para rodar atrás do load balancer").
- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08, "chore: remove script de deploy da vps").
- Arquivo: `app/Http/Middleware/TrustProxies.php` (`Request::HEADER_X_FORWARDED_AWS_ELB`).
- Rastro: `contexto/slack/arquitetura.md` (2021-06-07, "a migração da VPS pra AWS terminou ... a VPS desliga dia 30") e `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").

## Needs Input

**Motivo da migração.** Nenhuma fonte registra *por que* a Horalis trocou a VPS pela AWS — apenas o anúncio de que a migração terminou. Hipóteses como crescimento ou redução de custo são plausíveis, mas não há rastro que as sustente. **Alternativas consideradas** também não estão registradas.
