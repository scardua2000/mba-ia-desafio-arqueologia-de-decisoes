# ADR-010: Criptografia de CPF e notas clínicas com busca por hash

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

A DPO orientou que, antes da unificação dos dados de clínicas, CPF e notas clínicas fossem criptografados pela aplicação. Explicou que criptografia de disco do banco gerenciado não protegia contra consultas e sugeriu hash com chave para preservar a busca por CPF ([e-mail, 03/05/2022](../../contexto/emails/2022-05-03-dpo-criptografia.md)).

## Opções consideradas

- Criptografia de campos com hash do CPF calculado com chave, preservando busca.
- Confiar apenas na criptografia em repouso do banco: a DPO explicou que ela protege outro cenário e não substitui a proteção de campos diante de consultas.
- **Needs Input:** não há comparação registrada entre implementações de criptografia de campo ou de busca por hash.

## Decisão

Em 2022-05-04 Rafael aceitou criptografar CPF e notas clínicas e manter hash para busca antes de qualquer unificação. A ata de 20/05 detalha o cast `encrypted` e HMAC-SHA256 com chave própria ([e-mail](../../contexto/emails/2022-05-03-dpo-criptografia.md); [ata](../../contexto/atas/2022-05-20-reuniao-tenancy.md)).

A DPO também recomendou manter a criptografia de disco, atualizar o RIPD, manter testes de isolamento e restringir e registrar o acesso direto ao banco de produção. São recomendações do [e-mail](../../contexto/emails/2022-05-03-dpo-criptografia.md), não comprovação de sua execução.

## Consequências

### Positivas

- A DPO registra que os campos ficam criptografados na tabela e que a busca pode comparar o hash com chave.

### Negativas

- A recomendação exige converter dados existentes antes da unificação e manter a chave do hash separada do banco ([e-mail](../../contexto/emails/2022-05-03-dpo-criptografia.md)).
- A ata de 20/05 relata casts e hash em produção desde 17/05, mas ainda pede confirmação da conversão de todos os schemas. **Needs Input:** comprovação de que a conversão integral terminou antes da unificação; o relato da janela concluída em 27/06 não confirma especificamente essa pré-condição.

## Evidências

- `1be1d22`: `app/Models/Paciente.php`, `app/Models/Agendamento.php`; `98ff77d`: `app/Criptografia/HashCpf.php`; `1896d92`: `app/Console/Commands/CriptografarDadosPacientes.php`.
- [E-mail da DPO e resposta de Rafael](../../contexto/emails/2022-05-03-dpo-criptografia.md); [ata de multi-tenancy](../../contexto/atas/2022-05-20-reuniao-tenancy.md); [Slack de arquitetura, 27/06/2022](../../contexto/slack/arquitetura.md).
