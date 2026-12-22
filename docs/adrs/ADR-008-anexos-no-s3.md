# ADR-008: Anexos em armazenamento de objetos (S3) com URL pré-assinada

* Status: accepted
* Date: 2021-08-10

## Contexto

Ao subir uma segunda instância da aplicação atrás do balanceador, apareceu o problema do "anexo sumido": o upload caía numa instância (para `storage/app/anexos`, disco local) e o download caía na outra, que não tinha o arquivo — 404 intermitente. O disco local não sobrevive a múltiplas instâncias.

## Opções consideradas

1. **Anexos no S3, download por URL pré-assinada** (escolhida).
2. Manter disco local — insustentável com duas instâncias atrás do balanceador (a reprodução do erro intermitente confirmou).

## Decisão

Anexos passam para o S3 (bucket com bloqueio de acesso público e criptografia, e role da aplicação só com `put`/`get`). O download usa URL pré-assinada (`temporaryUrl`) que expira em poucos minutos, então o arquivo nunca fica público. Um comando `anexos:migrar-para-s3` copia os arquivos existentes do disco local e atualiza o caminho no banco. No ambiente de desenvolvimento, o S3 é simulado com MinIO no docker-compose.

## Consequências

### Positivas

- Anexos disponíveis para qualquer instância; arquivo nunca exposto publicamente.

### Negativas

- Dependência do S3; custo de armazenamento e de transferência.

## Evidências

- Commit `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10, "feat: disco s3 e serviço s3 local no compose").
- Commit `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11, "feat: anexos no s3 com url temporária").
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php`.
- Arquivo: `config/filesystems.php` (disco `s3`).
- Rastro: `contexto/slack/arquitetura.md` (2021-08-10, "anexos vão pro S3. download por URL pré-assinada").

## Relações

- **relates to** [ADR-009](ADR-009-sessoes-no-redis.md) (mesmo gatilho: segunda instância atrás do balanceador).

## Needs Input

Nenhum.
