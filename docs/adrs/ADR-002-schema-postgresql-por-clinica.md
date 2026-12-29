# ADR-002: Schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **superseded by:** [ADR-011](ADR-011-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

A ata de kickoff registra a orientação do advogado para isolar dados sensíveis das clínicas de modo que um erro de programação não os exponha entre clínicas ([ata](../../contexto/atas/2019-04-02-kickoff-tecnico.md)).

## Opções consideradas

- Um schema por clínica no PostgreSQL.
- Tabelas compartilhadas com coluna de clínica e filtro nas consultas, descartadas pelo risco de uma consulta sem filtro expor dados de outra clínica ([ata](../../contexto/atas/2019-04-02-kickoff-tecnico.md)).

## Decisão

Em 2019-04-02, a ata registra a escolha de um schema por clínica. O projeto inicial `c5c258b`, de 2019-04-01, já continha PostgreSQL no ambiente; isso não comprova que schemas por clínica já estavam implementados. A implementação compatível é posterior, em `7a4da6a`, de 2019-05-08. A ata não é prova da origem de qualquer implementação anterior a ela. A escolha foi substituída pela [ADR-011](ADR-011-schema-unico-com-tenant-id-e-escopo-global.md).

## Consequências

### Positivas

- Segundo a ata, uma consulta que esquecesse um filtro não enxergaria dados de outro schema.

### Negativas

- A ata registra a necessidade de criar schemas para novas clínicas e executar migrations em todos eles. O incidente posterior de migrations longas é documentado no [postmortem](../postmortems/2022-04-12-deploy-travado.md).

## Evidências

- `c5c258b`: `docker-compose.yml`; `7a4da6a`: `app/Http/Middleware/DefinirSchemaTenant.php` (no histórico); `797ec44`: `app/Console/Commands/TenantsMigrate.php` (no histórico).
- [Ata do kickoff, seção 3](../../contexto/atas/2019-04-02-kickoff-tecnico.md); [ata de multi-tenancy](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
