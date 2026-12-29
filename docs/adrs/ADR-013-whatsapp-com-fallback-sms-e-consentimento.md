# ADR-013: WhatsApp Cloud API com fallback SMS e consentimento

- **Status:** Accepted
- **Data:** 2023-09-12
- **amends:** [ADR-004](ADR-004-sms-twilio-e-interface-de-canais.md)

## Contexto

Em 12/09/2023 Rafael anunciou WhatsApp como canal principal, mantendo SMS de fallback. Ele relatou que o SMS era caro por mensagem e menos lido; a equipe apresentou números de um piloto de 40 clínicas, com faltas de 18% para 11% ([Slack geral](../../contexto/slack/geral.md)).

## Opções consideradas

- WhatsApp pela Cloud API direta da Meta, com fallback SMS.
- Permanecer só no SMS: Rafael apontou custo e menor leitura.
- Usar um BSP: Juliana relatou que dois foram avaliados e acrescentariam cobrança por mensagem e um intermediário com dados de pacientes.

A conversa registra ainda que a API direta usava template aprovado e chamada HTTP ([Slack geral](../../contexto/slack/geral.md)).

## Decisão

Em 2023-09-12 foi anunciado WhatsApp como principal para pacientes com aceite, com SMS quando não houvesse aceite ou o envio falhasse. A mudança amplia a estratégia de canais da [ADR-004](ADR-004-sms-twilio-e-interface-de-canais.md).

No código atual, `app/Lembretes/CanalComFallback.php` tenta o próximo canal quando o anterior não aceita o paciente ou lança exceção; isso não comprova fallback para falhas de entrega posteriores à chamada. Os canais exigem telefone, conforme `app/Lembretes/Canais/WhatsAppCloud.php` e `app/Lembretes/Canais/SmsTwilio.php`.

## Consequências

### Positivas

- O relato atribui ao piloto de 40 clínicas uma mudança de faltas de 18% para 11%; Marcos registra que a nova implementação de `CanalLembrete` exigiu pouca alteração no job.

### Negativas

- O SMS permanece como fallback e, segundo a conversa, tem custo por mensagem. A escolha também exige aceite e template aprovado, conforme o anúncio.
- **Needs Input:** o relato do piloto não demonstra causalidade independente nem comprova o mesmo resultado em todas as clínicas; não há avaliação posterior abrangente nas fontes examinadas.

## Evidências

- `174d1ba`: `app/Lembretes/Canais/WhatsAppCloud.php`; `e1dc55f`: `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`; `16d93d2`: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`.
- [Slack geral, 12/09/2023](../../contexto/slack/geral.md).
