# ADR-001: Monólito em Laravel com telas em Blade (sem front-end separado)

* Status: accepted
* Date: 2019-04-02

## Contexto

A Horalis nasceu como um MVP de três meses para três clínicas parceiras. No kickoff técnico de 02/04/2019 ficou definido o escopo (agenda, cadastro de pacientes, marcação/remarcação/cancelamento, lembrete por e-mail e relatório simples) e o prazo inegociável de três meses. Era preciso decidir a stack e a forma de construir o sistema com esse prazo.

O time fundador (Rafael e Juliana) dominava PHP e Laravel e já tinha entregue projetos assim.

## Opções consideradas

1. **Monólito PHP com Laravel, telas renderizadas no servidor em Blade** (escolhida).
2. **Back-end em Node com SPA em React** — descartada: ninguém no time tinha experiência real com a combinação e o prazo não comportava a curva de aprendizado nem manter dois projetos (API + front).

## Decisão

Um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade, sem front-end separado nem build de JavaScript. O visual vem de um CSS simples (`public/css/painel.css`). Banco PostgreSQL (o Rafael já havia deixado configurado antes do kickoff).

## Consequências

### Positivas

- Entrega rápida com a experiência que o time já tinha.
- Um único projeto para manter no prazo do MVP.

### Negativas

- Acoplamento entre a camada web e a lógica; qualquer evolução para app móvel exigiria expor uma API dentro do mesmo monólito (o que de fato aconteceu depois — ver ADR-006).
- Telas pouco dinâmicas (limitação aceita para o escopo do MVP).

## Evidências

- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01, "projeto inicial (laravel 5.8)").
- Commit `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01, "remove frontend do skeleton, vamos de blade puro").
- Arquivo: `composer.json` (dependência `laravel/framework`).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` (item 2 da pauta — decisão e motivos registrados).

## Needs Input

Nenhum. O motivo e a alternativa descartada estão registrados na ata.
