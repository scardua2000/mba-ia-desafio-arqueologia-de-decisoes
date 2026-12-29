# ADR-004: SMS Twilio e interface de canais

- **Status:** Accepted
- **Data:** 2020-03-10
- **amended by:** [ADR-013](ADR-013-whatsapp-com-fallback-sms-e-consentimento.md)

## Contexto

Helena relatou que clínicas diziam que pacientes não liam e-mail e pediam SMS; também havia pedidos por WhatsApp ([Slack de arquitetura, 10/03/2020](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- SMS por provedor externo, com Twilio e uma interface para canais.
- Manter somente e-mail e alterar texto ou horários: Helena avaliou que não resolveria a baixa leitura.
- WhatsApp: Juliana apontou que a opção oficial era então mais burocrática; a interface deixaria aberta a inclusão posterior.

As opções e avaliações constam no [Slack de arquitetura](../../contexto/slack/arquitetura.md).

## Decisão

Em 2020-03-10, Rafael escolheu SMS com Twilio e uma interface `CanalLembrete`, evitando chamar o provedor diretamente do job. O canal seria configurado no ambiente. A [ADR-013](ADR-013-whatsapp-com-fallback-sms-e-consentimento.md) altera posteriormente a estratégia de canais.

## Consequências

### Positivas

- A interface permitia acrescentar outro canal como implementação; a fonte de 2023 relata que o WhatsApp entrou dessa forma ([Slack de arquitetura](../../contexto/slack/arquitetura.md); [Slack geral](../../contexto/slack/geral.md)).

### Negativas

- O envio de SMS tem custo por mensagem, mencionado na conversa de março de 2020 ([Slack](../../contexto/slack/arquitetura.md)).
- **Needs Input:** não foi registrado ali um balanço de outras consequências negativas da interface ou da escolha do provedor.

## Evidências

- `850b301`: `app/Lembretes/CanalLembrete.php`; `8aad430`: `app/Lembretes/Canais/SmsTwilio.php`; `ecca671`: `config/lembretes.php`.
- [Slack de arquitetura, 10–16/03/2020](../../contexto/slack/arquitetura.md).
