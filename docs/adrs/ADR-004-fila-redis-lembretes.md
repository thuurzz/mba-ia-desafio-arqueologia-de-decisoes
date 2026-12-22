# ADR-004: Lembretes assíncronos em fila Redis com worker dedicado

* Status: accepted
* Date: 2020-02-12

## Contexto

Em fevereiro de 2020 a Clínica Movimento reclamou de pacientes recebendo o lembrete duas ou três vezes. A causa: o `lembretes:enviar` levou 14 minutos numa execução, e como o cron chama a cada 10 minutos, a execução seguinte começava antes da anterior terminar e as duas pegavam os mesmos agendamentos. O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde.

## Opções consideradas

1. **Fila Redis + worker dedicado** (escolhida).
2. **Driver `database`** — descartada: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, que já ficava apertado na VPS; e havia dúvida sobre em qual schema essa tabela ficaria.
3. **SQS** — descartada: a Horalis não estava na AWS naquele momento.

## Decisão

Subir um contêiner Redis na VPS e rodar o worker num contêiner separado. O comando vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default`). Inclui `withoutOverlapping` e uma trava no cache por agendamento para não despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O enfileiramento passou a rodar em ~3 segundos; fim das duplicações.
- Envio deixa de ser síncrono e bloqueante no comando do cron.

### Negativas

- Mais uma peça de infraestrutura (Redis + worker) para operar.

## Evidências

- Commit `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12, "redis e worker no docker-compose").
- Commit `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13, "job de envio do lembrete").
- Commit `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar").
- Arquivo: `app/Jobs/EnviarLembreteAgendamento.php`.
- Arquivo: `config/queue.php` (`QUEUE_CONNECTION=redis`).
- Rastro: `contexto/slack/arquitetura.md` (2020-02-12, discussão e decisão "redis + worker dedicado").

## Relações

- **supersedes** [ADR-003](ADR-003-lembrete-email-sincrono.md).

## Needs Input

Nenhum.
