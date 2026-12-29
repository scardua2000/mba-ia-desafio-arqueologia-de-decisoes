# Índice de decisões arquiteturais

As datas indicam a decisão registrada nas fontes, com a ressalva da ADR-007: ali a data é a do relato de conclusão, pois a deliberação não está datada. `Needs Input` identifica informação não encontrada nas fontes examinadas.

## Linha do tempo

| Número | Decisão | Status | Data |
|---|---|---|---|
| 001 | [Monólito Laravel com Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [Schema PostgreSQL por clínica](ADR-002-schema-postgresql-por-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Redis e worker para lembretes](ADR-003-redis-e-worker-para-lembretes.md) | Accepted | 2020-02-12 |
| 004 | [SMS Twilio e interface de canais](ADR-004-sms-twilio-e-interface-de-canais.md) | Accepted | 2020-03-10 |
| 005 | [API REST versionada na URL](ADR-005-api-rest-versionada-na-url.md) | Accepted | 2021-02-17 |
| 006 | [Sanctum e token por dispositivo](ADR-006-sanctum-e-token-por-dispositivo.md) | Accepted | 2021-02-17 |
| 007 | [Migração da VPS para AWS](ADR-007-migracao-da-vps-para-aws.md) | Accepted | 2021-06-07 |
| 008 | [Anexos em S3 com URL temporária](ADR-008-anexos-em-s3-com-url-temporaria.md) | Accepted | 2021-08-10 |
| 009 | [Sessões compartilhadas em Redis](ADR-009-sessoes-compartilhadas-em-redis.md) | Accepted | 2021-08-10 |
| 010 | [Criptografia de CPF e notas clínicas com busca por hash](ADR-010-criptografia-de-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 |
| 011 | [Schema único com tenant_id e escopo global](ADR-011-schema-unico-com-tenant-id-e-escopo-global.md) | Accepted | 2022-05-20 |
| 012 | [Rejeição de Scout e Meilisearch após teste](ADR-012-rejeicao-de-scout-e-meilisearch.md) | Rejected | 2023-06-06 |
| 013 | [WhatsApp Cloud API com fallback SMS e consentimento](ADR-013-whatsapp-com-fallback-sms-e-consentimento.md) | Accepted | 2023-09-12 |

## Relações

As setas indicam a relação nomeada no sentido da origem para o destino. A relação inversa da substituição e da emenda também está registrada nos metadados das respectivas ADRs.

```mermaid
flowchart LR
    A011["ADR-011: schema único"] -->|supersedes| A002["ADR-002: schema por clínica"]
    A011 -->|depends on| A010["ADR-010: criptografia de campos"]
    A013["ADR-013: WhatsApp e fallback"] -->|amends| A004["ADR-004: SMS e canais"]
```

## Candidatos avaliados sem ADR

Na regra dos 3 Es, avaliamos se a escolha é **estrutural**, se é **evidente** nas fontes e se é **estável** o bastante para registrar uma decisão duradoura. Falhar em um dos critérios basta para não abrir ADR própria nesta seleção.

| Candidato | Evidência | Avaliação pelos 3 Es |
|---|---|---|
| Pint em lugar de php-cs-fixer | `d179407`, `97ab0bf`; `pint.json`; [Slack geral](../../contexto/slack/geral.md), 10/01/2023 | Mudança evidente e presente no HEAD, mas **não estrutural**: trata de formatação. |
| Hotfix do fuso dos lembretes | `81c9949`; `app/Console/Commands/EnfileirarLembretes.php`; [Slack geral](../../contexto/slack/geral.md), 08/11/2022 | Correção evidente e mantida no código atual, mas **não estrutural**: corrige uma comparação localizada. |
| Timeout, tentativas e backoff do worker | `83763e2`; `app/Jobs/EnviarLembreteAgendamento.php`; [Slack de arquitetura](../../contexto/slack/arquitetura.md), 12/03/2024 | Ajuste evidente e presente no HEAD, mas **não estrutural** em relação à escolha existente de fila e worker. |
| Status faltou e realizado | `fc66a73`; `app/Models/Agendamento.php`; [Slack de arquitetura](../../contexto/slack/arquitetura.md), 05/10/2020 | Evolução de domínio evidente e mantida, mas **não estrutural** por si; não se identificou deliberação arquitetural correspondente. |
| Tags fixas das imagens locais | `989d7cc`; `docker-compose.yml`, `docker/Dockerfile` | Alteração evidente no ambiente local, mas não demonstra escolha **estrutural e estável de produção**. |
| Extração de disponibilidade | `e3b2252`, `8cd4f7d`; `app/Agenda/Disponibilidade.php` | Refatoração evidente e presente, mas não se identificou uma escolha **estrutural duradoura** independente a registrar. |

Outros candidatos foram avaliados, sem atribuir sua exclusão à regra dos 3 Es apenas por faltar documentação:

- **Eventos e listeners:** `8aad4ed`, `9c5c3ab`, `3f24942`; `app/Events/AgendamentoStatusAlterado.php`, `app/Providers/EventServiceProvider.php`. A implementação é observável; não foi identificada deliberação sobre motivo e alternativas. Pode ser estrutural; falta fonte para reconstruir a decisão.
- **PostgreSQL inicial:** `c5c258b`; `docker-compose.yml`; [ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md). A tecnologia estava configurada, mas a ata não registra escolha, motivo ou alternativas. Sua ausência de ADR não é julgamento de que banco de dados não seja estrutural.
- **Upgrades de framework:** `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `composer.json`, `docker/Dockerfile`; [Slack de arquitetura](../../contexto/slack/arquitetura.md), 05/07/2023. As mudanças são evidentes; não foram encontradas deliberações e alternativas que sustentem ADRs separadas. A falta de fonte não prova ausência de impacto estrutural.
