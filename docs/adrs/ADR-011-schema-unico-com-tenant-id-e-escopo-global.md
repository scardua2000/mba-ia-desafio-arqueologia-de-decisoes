# ADR-011: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **supersedes:** [ADR-002](ADR-002-schema-postgresql-por-clinica.md)
- **depends on:** [ADR-010](ADR-010-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto

No deploy de 12/04/2022, migrations sequenciais em 380 schemas levaram cerca de 5h30 e conviveram com o código novo, causando erros nas clínicas não migradas ([postmortem](../postmortems/2022-04-12-deploy-travado.md)). A reunião de 20/05 avaliou o crescimento desse tempo e o estado misto ([ata](../../contexto/atas/2022-05-20-reuniao-tenancy.md)).

## Opções consideradas

- Schema único com `tenant_id` e escopo global na aplicação: escolhida.
- Migrations paralelas por schema: descartadas porque reduziriam o tempo, mas manteriam seu crescimento, o estado misto e limites de carga do banco.
- Banco por clínica: descartado por piorar a operação de migrations e conexões.
- Schema único com RLS: descartado pelos cuidados com variáveis de sessão em conexões reutilizadas e pela falta de domínio da equipe.

Os motivos e avaliações acima são da [ata de 20/05](../../contexto/atas/2022-05-20-reuniao-tenancy.md).

## Decisão

Em 2022-05-20, a equipe escolheu schema único, coluna `tenant_id`, escopo global e identificação do tenant na aplicação. A ata condiciona a unificação à criptografia de campos e à conversão de dados existentes, decisão registrada na [ADR-010](ADR-010-criptografia-de-cpf-e-notas-clinicas.md); a comprovação da conversão integral antes da migração permanece **Needs Input**. Esta decisão substitui a [ADR-002](ADR-002-schema-postgresql-por-clinica.md).

A ata contemporânea afirma que eliminar o problema de deploy era o motivo e que economia no RDS seria efeito colateral, não motivo. Em 17/10/2023, Helena atribuiu a unificação à economia e Thiago confirmou queda da conta ([Slack geral](../../contexto/slack/geral.md)). Adota-se a ata para o motivo por registrar a deliberação no momento em que ocorreu; o relato posterior é preservado como divergente.

O Slack relata a janela concluída em 27/06/2022; o commit `827b1b7` remove código do modelo anterior em 28/06. São evidências de eventos distintos, não uma data única de implementação. A ata previa `tenant_id` no payload dos jobs; o job atual recebe apenas `agendamentoId`, portanto esse detalhe do plano não está comprovado na implementação atual ([Slack de arquitetura](../../contexto/slack/arquitetura.md); `app/Jobs/EnviarLembreteAgendamento.php`). O `app/Tenancy/TenantScope.php` atual adiciona filtro de tenant somente quando há contexto ativo.

## Consequências

### Positivas

- A ata prevê executar a migration uma vez e eliminar o estado misto entre schemas de clínicas; registra a redução de conexões e metadados como efeito colateral possível.

### Negativas

- A ata registra que consultas fora do escopo global podem expor dados entre clínicas e que a separação física deixa de existir. Testes de isolamento e revisão de consultas foram previstos como mitigação.
- **Needs Input:** confirmação documental da conversão integral antes da janela e explicação da divergência entre o payload previsto e o job atual.

## Evidências

- `396964c`: `app/Tenancy/TenantScope.php`; `08fab1a`: `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`; `827b1b7`: `app/Jobs/EnviarLembreteAgendamento.php`; `9356b12`: `routes/api.php`.
- [Ata de multi-tenancy](../../contexto/atas/2022-05-20-reuniao-tenancy.md); [postmortem](../postmortems/2022-04-12-deploy-travado.md); [Slack de arquitetura](../../contexto/slack/arquitetura.md); [Slack geral](../../contexto/slack/geral.md).
