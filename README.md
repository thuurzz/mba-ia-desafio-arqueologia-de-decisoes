# Arqueologia de Decisões — Reconstruindo o Porquê de um Legado

Reconstrução das decisões arquiteturais da Horalis (2019–2025) e do retrato da arquitetura atual, a partir do código, do histórico do git e de rastros incompletos — sem inventar nada.

> Enunciado original: [desafio "Arqueologia de Decisões"](https://plataforma.fullcycle.com.br/courses/a091b0fe-a5c6-4287-a3d3-1ec61defcfd3/430/224/266/conteudos?projeto=70&fase=314).

## Onde está cada parte da entrega

| Artefato | Local | O que contém |
|----------|-------|--------------|
| ADRs | [`docs/adrs/`](docs/adrs/) | 13 ADRs (MADR) das decisões de 2019 a 2025 |
| Índice das ADRs | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo, grafo de relações e candidatos descartados |
| HLD | [`docs/HLD.md`](docs/HLD.md) | Retrato da arquitetura como está no HEAD |
| C4 (níveis 1–3) | [`docs/c4/`](docs/c4/) | `horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml` |

**Ordem sugerida de leitura:** comece por [`docs/adrs/README.md`](docs/adrs/README.md) (o mapa), depois as ADRs em ordem numérica, então o [`docs/HLD.md`](docs/HLD.md) e, por fim, os diagramas C4. O índice e o HLD são os dois "pontos de entrada": o primeiro conta a história das decisões, o segundo descreve o sistema de hoje.

## Ferramentas de IA usadas

- **Hermes Agent (Blue)** — o agente que conduziu a investigação e a redação. Papel: ler e cruzar as fontes (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/` e o histórico git), propor o conjunto de decisões, redigir as ADRs em MADR e gerar os diagramas C4. Toda afirmação dele foi conferida contra o código e o histórico antes de ser aceita.
- **`git` + `gh` CLI** — material de trabalho para o histórico (fork, clone completo, `git log`, `git cat-file -e`, `git log --oneline -- <caminho>`). Não é "IA", mas foi a ferramenta de verificação que sustentou as evidências.
- **PlantUML (C4-PlantUML)** — renderização/validação dos diagramas (`java -jar plantuml.jar -checkonly`).

## Como organizei o trabalho

A ordem foi deliberada: **evidência antes de redação**, e a verificação de cada afirmação contra a fonte antes de aceitá-la.

1. **Li o material de contexto primeiro** (`contexto/LEIA-ME.md`), como orienta a própria pasta — para entender o que a tech lead conseguiu recuperar e o que se perdeu.
2. **Li as fontes na íntegra**: as duas atas, o e-mail da DPO, os dois canais do Slack, o `ARQUITETURA.md` de 2019 e o postmortem de 2022.
3. **Cruzei com o histórico git** (163 commits, 6 autores, abr/2019 → nov/2025): para cada decisão percebida nas fontes, procurei o commit e o arquivo que a implementam.
4. **Montei o mapa de decisões + evidências** (hash + caminho de arquivo + rastro), separando o que é *decisão arquitetural* do que é *feature* ou *rotina* (regra dos 3 Es).
5. **Redigi as ADRs** em formato MADR, uma por decisão, na ordem cronológica.
6. **Escrevi o HLD** contra o estado do HEAD (conferindo cada tecnologia no código e no `docker-compose.yml`).
7. **Desenhei os C4** (C1→C3) e rodei o mesmo `-checkonly` do avaliador desde o primeiro nível.
8. **Verifiquei tudo programaticamente** antes de fechar: `git cat-file -e <hash>` para cada hash citado e `git log main --oneline -- <caminho>` para cada caminho.

## Prompts que usei

### 1. Mapear decisões a evidências

```text
Leia o histórico git completo (git log --reverse, com data, autor e
mensagem) e as fontes em contexto/, docs/ARQUITETURA.md e
docs/postmortems/. Para cada decisão arquitetural que você encontrar,
produza uma entrada com: (a) a decisão, (b) a data sustentada por um
commit ou rastro, (c) o hash do commit e o caminho do arquivo que a
implementam, (d) o rastro que explica o PORQUÊ. Onde a fonte não
explicar o porquê ou as alternativas, escreva "Needs Input" — nunca
preencha com o que parece razoável.
```

### 2. Investigar o motivo da migração para a AWS

```text
A migração da VPS para a AWS está registrada como tendo acontecido
(Slack 2021-06-07), mas quero saber POR QUÊ. Varra os commits de
2021-03 a 2021-08, as mensagens de commit, o Slack e as atas.
Responda uma das duas coisas: (1) a fonte que registra o motivo, com
a citação exata; ou (2) "nenhuma fonte registra o motivo". Se a
resposta for hipótese (ex.: "crescimento", "custo"), descarte — não
é evidência, é inferência.
```

## Erros da IA que peguei

### 1. Inferência apresentada como evidência (motivo da migração AWS)

O agente propôs "crescimento/escala" como motivo da migração VPS→AWS, argumentando pela sequência de eventos (app do paciente em fev/2021 → load balancer em maio → AWS em junho). **Evidência que denunciou o erro:** nenhuma — ao pedir a fonte, o agente não encontrou commit, mensagem de Slack nem ata que dissesse *por que* migraram; só o anúncio de que terminou. **Correção:** o motivo e as alternativas ficaram marcados como `Needs Input` no ADR-007, em vez de uma explicação plausível mas sem lastro.

### 2. Numeração das ADRs fora da ordem cronológica

O agente numerou a ADR do Meilisearch (decisão de junho de 2023) *depois* da ADR do WhatsApp (setembro de 2023), violando a regra "numeração segue a ordem das datas". **Evidência que denunciou o erro:** um script de verificação que compara a data de cada ADR com a ordem dos números — a lista de datas não estava em ordem crescente. **Correção:** renumerei as duas ADRs (Meilisearch virou ADR-012, WhatsApp ADR-013) e ajustei as referências cruzadas (`amends`/`amended by`).

### 3. A IA foi "rápida e convincente" ao listar decisões

Ao propor o conjunto inicial, o agente tendeu a listar *features* (teleconsulta, lista de espera, relatório de faltas) como decisões arquiteturais. **Evidência:** aplicando a regra dos 3 Es, esses casos não são estruturais/evidentes/estáveis — são produto. **Correção:** foram movidos para a lista de "candidatos que não viraram ADR" no índice.

## Sobre as evidências

Cada ADR cita ao menos um hash de commit e um caminho de arquivo. Todos os hashes citados existem no fork (`git cat-file -e <hash>`), e todos os caminhos existem no HEAD ou em algum commit da `main` (`git log main --oneline -- <caminho>`). O histórico do repositório base ficou intacto — este trabalho entra por cima, apenas em `docs/` e no `README.md`.
