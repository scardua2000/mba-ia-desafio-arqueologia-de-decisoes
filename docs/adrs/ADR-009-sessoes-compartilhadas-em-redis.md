# ADR-009: Sessões compartilhadas em Redis

- **Status:** Accepted
- **Data:** 2021-08-10

## Contexto

Com duas instâncias, a equipe associou deslogamentos à sessão guardada em arquivo local: ao trocar de instância, a sessão não estava disponível. A segunda instância foi retirada temporariamente ([Slack de arquitetura, 10/08/2021](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- Guardar sessões no Redis já existente no ElastiCache.
- A sessão em arquivo local era o estado anterior, identificado na conversa como origem do problema.
- **Needs Input:** outras alternativas de sessão compartilhada e seus critérios não foram registrados na conversa.

## Decisão

Em 2021-08-10 Rafael decidiu mudar a sessão para Redis no mesmo movimento de tornar os anexos compartilhados. O commit `4e96d46` ajusta a configuração em 17/08; em 18/08 o Slack relata duas instâncias novamente no balanceador.

## Consequências

### Positivas

- A sessão deixa de depender do arquivo local de uma instância; o relato posterior registra duas instâncias novamente em operação ([Slack](../../contexto/slack/arquitetura.md)).

### Negativas

- A sessão passa a depender do Redis existente, conforme a configuração escolhida.
- **Needs Input:** não há avaliação registrada de indisponibilidade, custos ou outras consequências negativas específicas.

## Evidências

- `4e96d46`: `config/session.php`, `config/cache.php`, `.env.example`.
- [Slack de arquitetura, 10–18/08/2021](../../contexto/slack/arquitetura.md).
