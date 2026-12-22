# ADR-010: Criptografia em nível de campo para CPF e notas clínicas

* Status: accepted
* Date: 2022-05-04

## Contexto

Ao avaliar a unificação da base de dados (todas as clínicas num único espaço), a DPO Paula Mendes foi consultada. A orientação foi: com a separação física deixando de existir, CPF e notas clínicas (dado de saúde, sensível) precisam de criptografia em nível de campo, gravados já criptografados pela aplicação; e a busca por CPF precisa continuar funcionando via um hash com chave. A criptografia em repouso do banco gerenciado não bastaria para esse cenário.

## Opções consideradas

1. **Criptografia de campo (`cpf` e `notas_clinicas` com cast `encrypted` do Laravel) + coluna `cpf_hash` (HMAC-SHA256 com chave própria) para busca** (escolhida).
2. Unificar a base sem criptografia antes — descartada pela orientação da DPO ("não fazer as duas coisas ao mesmo tempo nem criptografar depois").

## Decisão

Criptografar `cpf` e `notas_clinicas` campo a campo usando o cast `encrypted` do Laravel, e gravar um `cpf_hash` (HMAC-SHA256 com chave própria, separada do banco) para permitir a busca por CPF sem reverter ao número. Os dados existentes são convertidos em todos os schemas por um comando (`criptografar-dados-pacientes`).

## Consequências

### Positivas

- Dados sensíveis ilegíveis para quem olhar diretamente a tabela; busca por CPF preservada.

### Negativas

- A busca só funciona pelo hash; comparações/reordenação sobre o campo criptografado deixam de ser possíveis.

## Evidências

- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10, "feat: criptografia de cpf e notas clínicas").
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12, "feat: busca de paciente por cpf com hash").
- Arquivo: `app/Criptografia/HashCpf.php`.
- Arquivo: `app/Console/Commands/CriptografarDadosPacientes.php`.
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 03/05 e resposta do Rafael em 04/05).

## Relações

- **relates to** [ADR-011](ADR-011-unificacao-multi-tenancy.md) (a criptografia foi condição para a unificação).

## Needs Input

Nenhum.
