# ADR-001: Monólito Laravel com Blade

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

O MVP tinha três meses para atender três clínicas; as telas previstas eram principalmente formulários e listagens. A equipe tinha experiência com PHP e Laravel ([ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md)).

## Opções consideradas

- Monólito PHP/Laravel com renderização Blade, sem frontend separado.
- Backend Node com SPA React, descartado por falta de experiência da equipe com a combinação e pelo prazo ([ata](../../contexto/atas/2019-04-02-kickoff-tecnico.md)).

## Decisão

A ata de 2019-04-02 registra a escolha de um monólito Laravel com Blade. O projeto inicial em `c5c258b` e a remoção do frontend do skeleton em `92b00f0` são de 2019-04-01, anteriores à ata: ela registra a decisão e os motivos, mas não prova a origem cronológica da implementação anterior.

## Consequências

### Positivas

- A escolha aproveitava a experiência da equipe e evitava manter projetos separados dentro do prazo do MVP, conforme a ata.

### Negativas

- **Needs Input:** a ata não registra uma consequência negativa específica da escolha nem o processo que antecedeu os commits de 01/04.

## Evidências

- Commits `c5c258b` e `92b00f0`: `composer.json`, `webpack.mix.js` (este último no histórico).
- [Ata do kickoff, seções 1 e 2](../../contexto/atas/2019-04-02-kickoff-tecnico.md).
