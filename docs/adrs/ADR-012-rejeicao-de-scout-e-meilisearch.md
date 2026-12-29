# ADR-012: Rejeição de Scout e Meilisearch após teste

- **Status:** Rejected
- **Data:** 2023-06-06

## Contexto

Em 09/05/2023 Marcos relatou que a busca de pacientes não encontrava nomes com erro ou sem acento. A equipe concordou em testar Laravel Scout e Meilisearch, explicitamente como experimento ([Slack geral](../../contexto/slack/geral.md)).

## Opções consideradas

- Manter a busca experimental com Scout e Meilisearch.
- Reverter o experimento e continuar com busca no banco; Thiago observou que o banco atendia ao volume de então e que o filtro por nome poderia ser melhorado se necessário ([Slack geral](../../contexto/slack/geral.md)).

## Decisão

Em 2023-06-06 Rafael autorizou reverter o experimento. O Slack registra três reversões na main e, no dia seguinte, o desligamento do container. Scout/Meilisearch são aqui um experimento rejeitado, não tecnologia descrita como atual.

## Consequências

### Positivas

- Segundo Marcos, a reversão evitou manter o serviço adicional, seu índice, reindexação, backup e alerta para um ganho considerado pequeno no volume da época.

### Negativas

- O teste havia sido motivado por reclamações sobre erros de digitação e acentos; a fonte não apresenta uma solução implantada para essa limitação após a reversão.
- Durante o experimento, o Slack registra índice desatualizado após reinício e necessidade de reindexação.
- **Needs Input:** métricas detalhadas do teste e avaliação posterior da busca no banco não estão no rastro.

## Evidências

- `a08461f`: `config/scout.php` (no histórico); `0494bd3`: `docker-compose.yml`; `8629f57` e `a9de541`: `app/Http/Controllers/PacienteController.php`; `307e564`: `docker-compose.yml`; `c99efbb`: `composer.json`.
- [Slack geral, 09/05–07/06/2023](../../contexto/slack/geral.md).
