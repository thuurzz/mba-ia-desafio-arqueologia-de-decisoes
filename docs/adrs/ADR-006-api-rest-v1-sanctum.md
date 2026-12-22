# ADR-006: API REST versionada (`/api/v1`) com autenticação por token (Sanctum)

* Status: accepted
* Date: 2021-02-17

## Contexto

O escopo do app do paciente foi fechado (ver horários livres, marcar, ver agendamentos e cancelar). Até então tudo era Blade; o app precisaria de uma API. Como app de loja não dá para forçar atualização, pacientes ficariam meses com versões antigas instaladas — o contrato não poderia quebrar.

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)** (escolhida).
2. **Versão no header HTTP** — considerada "mais correta" por Marcos, mas descartada: a versão na URL é mais fácil de enxergar no log e de rotear, e no app é só a base URL.
3. **JWT (tymon/jwt-auth)** — descartada: token stateless é difícil de revogar (paciente perde o celular ou é bloqueado); reinventaria sessão em cima de JWT.
4. **Sanctum** — token opaco guardado no banco, revogar é apagar a linha; oficial do Laravel (menos uma dependência de terceiro).

## Decisão

API REST versionada na URL (`/api/v1/...`), morando no mesmo monólito em `routes/api.php`, com autenticação por Sanctum (um token por dispositivo). Se o contrato mudar muito, vira `/api/v2` e a v1 continua viva até os pacientes atualizarem. O token do paciente fica no schema da clínica: o app manda o slug no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum.

## Consequências

### Positivas

- Contrato estável para o app; revogação simples de token.

### Negativas

- Custo de manter versões antigas da API vivas enquanto houver app desatualizado.

## Evidências

- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02, "feat(api): instala sanctum").
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04, "feat(api): login do paciente por token").
- Arquivo: `routes/api.php`.
- Arquivo: `config/sanctum.php`.
- Rastro: `contexto/slack/arquitetura.md` (2021-02-17, decisão "REST, /api/v1, Sanctum com um token por dispositivo").

## Needs Input

Nenhum.
