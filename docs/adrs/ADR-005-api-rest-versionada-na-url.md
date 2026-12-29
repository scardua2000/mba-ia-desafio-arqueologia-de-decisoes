# ADR-005: API REST versionada na URL

- **Status:** Accepted
- **Data:** 2021-02-17

## Contexto

O app do paciente precisaria consumir uma API e não seria possível forçar rapidamente a atualização de todos os aplicativos instalados. A equipe discutiu manter a versão antiga quando mudanças quebrassem contrato ([Slack de arquitetura, 17/02/2021](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- API REST no monólito com versão na URL, por exemplo `/api/v1`.
- Versão em header: Beatriz observou que a URL seria mais fácil de identificar nos logs e de rotear ([Slack](../../contexto/slack/arquitetura.md)).

## Decisão

Em 2021-02-17, Rafael aceitou a versão na URL. A API ficaria no monólito, em `routes/api.php`. O documento de 2019 mencionava GraphQL como plano futuro, não como implementação comprovada ([arquitetura de 2019](../ARQUITETURA.md)).

## Consequências

### Positivas

- A discussão registra a intenção de manter a v1 para apps antigos e a vantagem de visibilidade da versão nos logs e no roteamento.

### Negativas

- A manutenção de uma v1 até a atualização dos aplicativos foi explicitamente prevista na discussão.
- **Needs Input:** não há na conversa uma avaliação registrada de outros custos ou consequências negativas.

## Evidências

- `4381c6b`: `routes/api.php`; `b267361`: `app/Http/Controllers/Api/V1/AgendamentoController.php` e `routes/api.php`.
- [Slack de arquitetura, 17/02 e 24/03/2021](../../contexto/slack/arquitetura.md); [arquitetura de 2019](../ARQUITETURA.md).
