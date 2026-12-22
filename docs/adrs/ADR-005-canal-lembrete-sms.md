# ADR-005: Abstração de canal de lembrete (`CanalLembrete`) e SMS via Twilio

* Status: accepted
* Date: 2020-03-10

## Contexto

As clínicas relataram que o paciente não lia e-mail (a Odonto Vila Mariana mediu 22% de faltas em fevereiro). A Helena trouxe o pedido das clínicas por SMS — e, a longo prazo, WhatsApp. Ficar só no e-mail não resolveria as faltas.

## Opções consideradas

1. **SMS com provedor externo (Twilio)**, atrás de uma interface `CanalLembrete` (escolhida).
2. Melhorar o e-mail (texto/horário) — descartada: o paciente não abria o e-mail; não era questão de horário.

## Decisão

O job de lembrete deixa de chamar o e-mail diretamente e passa a usar uma interface `CanalLembrete` com o método `enviar($paciente, $mensagem)`. O e-mail vira uma implementação da interface, o SMS (Twilio) é outra implementação, e futuros canais (como WhatsApp) seriam apenas mais uma. O canal é único para todo mundo, configurado no `.env` (por enquanto).

## Consequências

### Positivas

- Novos canais são adicionados sem mexer no job (a interface de 2020 "se pagou" quando o WhatsApp entrou em 2023 — ver ADR-013).

### Negativas

- Dependência de um provedor externo pago (Twilio) e de suas credenciais.

## Evidências

- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10, "interface de canal pros lembretes").
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12, "canal de sms (twilio)").
- Arquivo: `app/Lembretes/CanalLembrete.php`.
- Arquivo: `app/Lembretes/Canais/SmsTwilio.php`.
- Rastro: `contexto/slack/arquitetura.md` (2020-03-10, Rafael: "vamos de SMS"; "cria uma interface CanalLembrete ... o e-mail vira só uma implementação dela").

## Relações

- **relates to** [ADR-004](ADR-004-fila-redis-lembretes.md) (o canal é usado pelo job na fila).
- **amended by** [ADR-013](ADR-013-whatsapp-cloud-api.md).

## Needs Input

Nenhum.
