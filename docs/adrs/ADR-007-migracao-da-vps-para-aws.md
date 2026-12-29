# ADR-007: Migração da VPS para AWS

- **Status:** Accepted
- **Data:** 2021-06-07

## Contexto

O documento de 2019 descrevia uma VPS única. Em 2021-06-07 Rafael relatou que a migração havia terminado na sexta-feira anterior e mencionou RDS, ElastiCache, aplicação e worker na AWS ([arquitetura de 2019](../ARQUITETURA.md); [Slack de arquitetura](../../contexto/slack/arquitetura.md)).

## Opções consideradas

- A opção registrada como executada foi migrar da VPS para a AWS.
- **Needs Input:** não foram encontradas alternativas avaliadas nem seus critérios de comparação.

## Decisão

Registra-se a migração para AWS como concluída pelo relato de 2021-06-07, data usada neste registro. **Needs Input:** a data exata da deliberação e os motivos da escolha não aparecem nas fontes examinadas. A data do relato não deve ser tomada como a data da decisão ou do término efetivo.

## Consequências

### Positivas

- **Needs Input:** não foi encontrada avaliação fundamentada dos benefícios que motivaram ou decorreram da migração.

### Negativas

- **Needs Input:** não foram encontradas consequências negativas ou custos atribuídos à decisão.

## Evidências

- `69b2887`, 2021-05-11: `app/Http/Middleware/TrustProxies.php`; `cad4e26`, 2021-06-08: remoção de `scripts/deploy.sh` (no histórico). Esses commits não explicam o motivo da migração.
- [Slack de arquitetura, 07/06/2021](../../contexto/slack/arquitetura.md); [arquitetura de 2019](../ARQUITETURA.md).
