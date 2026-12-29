# ADR-006: Sanctum e token por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17

## Contexto

A equipe precisava autenticar pacientes no aplicativo e discutiu como revogar o acesso se o paciente perdesse o celular ou fosse bloqueado pela clínica ([Slack de arquitetura, 17/02/2021](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- Laravel Sanctum, com token opaco armazenado no banco.
- JWT com blacklist no cache ou token curto e refresh, discutido como solução para revogação.

Rafael apontou a revogação pela exclusão da linha no banco; Beatriz observou que Sanctum era oficial do Laravel. Esses argumentos constam no [Slack](../../contexto/slack/arquitetura.md).

## Decisão

Em 2021-02-17 a equipe fechou Sanctum com um token por dispositivo para a API. O desenho então discutido usava o schema da clínica e um cabeçalho para identificação anterior ao Sanctum; o modelo de tenant foi alterado posteriormente, de modo que esse detalhe histórico não descreve o HEAD ([Slack](../../contexto/slack/arquitetura.md); `9356b12`).

No HEAD, `app/Http/Controllers/Api/V1/AuthController.php` aceita nome de dispositivo opcional e cria token no login, sem remover token anterior nesse método. **Needs Input:** não se comprovou a aplicação da regra de um único token por dispositivo.

## Consequências

### Positivas

- A conversa registra a possibilidade de revogar o token excluindo seu registro e o uso de uma solução oficial do Laravel.

### Negativas

- O desenho escolhido mantém tokens no banco, conforme a discussão.
- **Needs Input:** a fonte não registra uma análise de custos ou outras consequências negativas do Sanctum escolhido.

## Evidências

- `4381c6b`: `composer.json`, `routes/api.php`; `e75f608`: `app/Http/Controllers/Api/V1/AuthController.php`; `9356b12`: `routes/api.php`.
- [Slack de arquitetura, 17–18/02/2021](../../contexto/slack/arquitetura.md).
