# ADR-008: Anexos em S3 com URL temporária

- **Status:** Accepted
- **Data:** 2021-08-10

## Contexto

Ao colocar uma segunda instância atrás do balanceador, a equipe reproduziu 404 em anexos: o upload atingia uma instância e o download, outra; os arquivos estavam no disco local ([Slack de arquitetura, 10/08/2021](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- Migrar anexos para S3, com acesso privado e download por URL temporária.
- O armazenamento local anterior foi identificado como causa do problema entre instâncias. A segunda instância foi retirada temporariamente.
- **Needs Input:** a conversa não documenta outras alternativas de armazenamento compartilhado consideradas nem sua comparação.

## Decisão

Em 2021-08-10 Rafael determinou que os anexos fossem para S3, com `temporaryUrl` de poucos minutos e sem arquivo público. O Slack registra a cópia dos anexos e o retorno da segunda instância em 18/08 ([Slack](../../contexto/slack/arquitetura.md)).

## Consequências

### Positivas

- O relato de 18/08 registra teste bem-sucedido de upload e download alternando instâncias; a URL temporária foi escolhida para que o arquivo não ficasse público.

### Negativas

- Foi necessário copiar os arquivos existentes; o Slack registra cerca de 41 mil arquivos e uma conferência posterior antes de apagar os locais.
- **Needs Input:** custos e outras consequências negativas não estão explicitados na discussão.

## Evidências

- `72295a3`: `docker-compose.yml`; `1eec607`: `app/Anexos/ArmazenamentoAnexos.php`; `220dd2e`: `app/Console/Commands/MigrarAnexosParaS3.php` (no histórico).
- [Slack de arquitetura, 10–19/08/2021](../../contexto/slack/arquitetura.md).
