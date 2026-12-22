# ADR-003: Lembrete de consulta enviado de forma síncrona por e-mail

* Status: superseded
* Date: 2019-06-04

## Contexto

O MVP precisava de lembrete de atendimento para o paciente por e-mail. Com apenas três clínicas parceiras, o volume era pequeno. O envio era feito por um comando agendado no cron, direto (síncrono), pelo SMTP configurado no `.env`.

## Opções consideradas

1. **Envio síncrono no comando do cron** (escolhida) — simples e suficiente para o volume do MVP.
2. Fila assíncrona — avaliada como desnecessária naquele momento ("por enquanto síncrono mesmo, são 3 clínicas").

## Decisão

O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos, percorre as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail de forma síncrona e grava `lembrete_enviado_em`.

## Consequências

### Positivas

- Simples de implementar e operar no início.

### Negativas

- Tempo de execução cresce com o volume; como o cron chama a cada 10 minutos, uma execução que demora mais faz a próxima começar antes de a anterior acabar, gerando lembretes duplicados (problema que motivou a ADR-004).

## Evidências

- Commit `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04, "lembrete de consulta por email").
- Arquivo: `app/Console/Kernel.php` (agendamento do comando).
- Arquivo: `app/Console/Commands/EnviarLembretes.php` (presente no histórico; renomeado para `EnfileirarLembretes` em 2020).
- Rastro: `contexto/slack/arquitetura.md` (2019-06-03, Juliana: "comando lembretes:enviar no cron a cada 10 min"; Rafael: "por enquanto síncrono mesmo, são 3 clínicas").

## Relações

- **superseded by** [ADR-004](ADR-004-fila-redis-lembretes.md).

## Needs Input

Nenhum.
