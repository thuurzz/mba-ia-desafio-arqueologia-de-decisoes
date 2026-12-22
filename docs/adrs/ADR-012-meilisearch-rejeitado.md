# ADR-012: Busca de pacientes com Laravel Scout + Meilisearch (avaliada e rejeitada)

* Status: rejected
* Date: 2023-06-06

## Contexto

As clínicas grandes reclamavam que a busca de pacientes não achava nomes digitados com erro ou sem acento. Marcos e Thiago propuseram testar Laravel Scout + Meilisearch (busca tolerante a erros de digitação), com o Meilisearch rodando num contêiner ao lado do worker.

## Opções consideradas

1. **Adotar Laravel Scout + Meilisearch** — testada por duas semanas e rejeitada.
2. **Manter a busca atual no banco** — escolhida ao final do teste (a busca atual dava conta do volume; se preciso, dava para melhorar o filtro por nome).

## Decisão

Após duas semanas de teste (índice, reindexação, alerta e backup), a adoção do Scout/Meilisearch **não compensou**: era mais um serviço para manter, e para o volume atual a diferença foi pequena (a maior clínica tinha ~30 mil pacientes). A decisão foi reverter — três reverts na main removem o Scout, o Meilisearch do compose e a busca nova.

## Consequências

### Positivas

- Não se adiciona um serviço extra (índice, reindexação, backup, alerta) sem ganho proporcional.

### Negativas

- A busca continua sem tolerância a erros de digitação; a demanda das clínicas grandes fica sem atendimento por ora.

## Evidências

- Commit `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16, "feat: busca de pacientes com scout (poc)").
- Commit `a9de541185860b5e164fdb14b2c329185673d6e7` (2023-06-06, "Revert 'feat: indexa pacientes no meilisearch'").
- Commit `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06, "Revert 'feat: busca de pacientes com scout (poc)'").
- Arquivo: `config/scout.php` (presente no histórico, removido no revert).
- Rastro: `contexto/slack/geral.md` (2023-05-09 a 2023-06-06, proposta, teste e decisão de reverter).

## Needs Input

Nenhum.
