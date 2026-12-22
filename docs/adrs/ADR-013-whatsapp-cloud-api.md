# ADR-013: WhatsApp (Cloud API) como canal principal de lembretes, com fallback para SMS

* Status: accepted
* Date: 2023-09-12

## Contexto

Desde 2020 o SMS era o canal de lembretes (ADR-005). Um piloto com 40 clínicas (julho e agosto de 2023) mostrou queda de faltas de 18% para 11% usando WhatsApp. O SMS, embora funcionasse, era caro por mensagem e o paciente lia muito menos que no WhatsApp.

## Opções consideradas

1. **WhatsApp direto pela Cloud API da Meta, com SMS como fallback** (escolhida).
2. **WhatsApp via BSP (intermediário)** — descartada: cobra por mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de paciente.

## Decisão

WhatsApp vira o canal principal de lembretes em todas as clínicas, entrando como mais uma implementação da interface `CanalLembrete` (a interface de 2020 se pagou — ver ADR-005). Uma cadeia `CanalComFallback` tenta o WhatsApp e, se falhar, cai para o SMS. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes. A integração usa a Cloud API direta (template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete).

## Consequências

### Positivas

- Queda nas faltas (18% → 11% no piloto) e menor custo por mensagem em relação ao SMS.

### Negativas

- Dependência da Meta; necessidade de opt-in (`aceita_whatsapp`) e de template aprovado.

## Evidências

- Commit `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05, "feat: canal de whatsapp pela cloud api").
- Commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12, "feat: whatsapp como canal principal com fallback para sms").
- Arquivo: `app/Lembretes/Canais/WhatsAppCloud.php`.
- Arquivo: `app/Lembretes/CanalComFallback.php`.
- Rastro: `contexto/slack/arquitetura.md` (2023-09-12, anúncio do canal principal e motivos).

## Relações

- **amends** [ADR-005](ADR-005-canal-lembrete-sms.md).

## Needs Input

Nenhum.
