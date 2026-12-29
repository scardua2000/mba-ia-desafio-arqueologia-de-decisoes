# ADR-003: Redis e worker para lembretes

- **Status:** Accepted
- **Data:** 2020-02-12

## Contexto

O canal de arquitetura relata lembretes duplicados: o envio síncrono por SMTP demorava 14 minutos e uma nova execução começava a cada dez minutos, antes da anterior terminar ([Slack, 11–18/02/2020](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- Fila Redis com worker dedicado.
- Driver database: Rafael apontou polling e locks sobre o PostgreSQL e dúvida sobre o schema da tabela de jobs.
- SQS: descartado naquele momento porque a equipe não estava na AWS e não queria abrir conta apenas para a fila.
- `withoutOverlapping` isolado: Juliana observou que evitaria sobreposição, mas poderia atrasar lembretes sem resolver o tempo de envio.

Essas opções e justificativas constam no [Slack de arquitetura](../../contexto/slack/arquitetura.md).

## Decisão

Em 2020-02-12 a equipe fechou Redis e worker dedicado: o comando selecionaria os lembretes e despacharia um job por lembrete na fila `notificacoes`. No dia anterior, Rafael havia proposto retirar o envio do comando e incluir `withoutOverlapping`; a conversa também registra a necessidade de uma trava contra despachos duplicados. O Slack registra o plano, sem que isso comprove por si só a implantação de cada trava.

## Consequências

### Positivas

- O relato de 17/02 informa que o enfileiramento passou a durar três segundos; em 18/02, não havia novas reclamações de duplicação desde o dia anterior ([Slack](../../contexto/slack/arquitetura.md)).

### Negativas

- A solução acrescenta Redis e worker à operação, conforme a própria decisão e `e4cf1d5`.
- **Needs Input:** não foi encontrado balanço posterior de custos ou de outras consequências negativas da decisão.

## Evidências

- `e4cf1d5`: `docker-compose.yml`; `2fb26b9`: `app/Jobs/EnviarLembreteAgendamento.php`; `d79772d` e `8142e75`: `app/Console/Commands/EnfileirarLembretes.php`.
- [Slack de arquitetura, 11–18/02/2020](../../contexto/slack/arquitetura.md).
