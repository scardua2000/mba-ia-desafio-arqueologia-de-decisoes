# Horalis — arqueologia de decisões com IA

Esta entrega reconstrói decisões arquiteturais da Horalis a partir do código, do histórico Git e de rastros incompletos. Distingue o que as fontes registram do que permanece **Needs Input**; não transforma um motivo plausível em fato. O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md) permanece no repositório-base.

## Ferramentas e condução

O aluno conduziu o trabalho: escreveu os pedidos, definiu as restrições, revisou o inventário, aprovou o conjunto de 13 ADRs e cada etapa e autorizou os commits e o push. A investigação foi feita com **aXet.code**, assistente de IA usado para explorar fontes, comparar código e histórico, produzir os documentos e executar verificações. Agentes de busca somente leitura do próprio aXet.code auxiliaram no levantamento de código e na revisão; seus resultados também precisaram ser confrontados com as fontes.

Git e GitHub CLI foram usados para examinar histórico, fork, objetos e caminhos; PlantUML e Java, para verificar os diagramas. Essas ferramentas não foram usadas como IA. Cada afirmação aceita sobre uma decisão foi confrontada com commit, arquivo ou rastro; onde a fonte não respondia, a lacuna foi marcada em vez de preenchida por inferência.

Os plugins do curso para gerar ADRs e C4 **não foram usados**. A condução foi por prompts diretos, com conferência das evidências e do formato solicitado; o repositório não contém o FDD pressuposto pelo gerador de C4 mencionado no enunciado.

## Organização da investigação

1. Foi criado o fork público e feito um clone completo, sem `--depth`; verificaram-se branch, limpeza, autores e histórico antes da exploração.
2. Leu-se primeiro [contexto/LEIA-ME.md](contexto/LEIA-ME.md), depois atas, e-mail, Slack, [arquitetura de 2019](docs/ARQUITETURA.md) e [postmortem](docs/postmortems/2022-04-12-deploy-travado.md). A linha do tempo Git distinguiu mudanças de deliberações e tarefas de rotina.
3. O código e o Compose do HEAD foram mapeados separadamente dos relatos históricos. As candidatas foram classificadas conforme a evidência: escolha e motivo comprovados, hipótese sem prova ou **Needs Input**. O aluno revisou o inventário e fechou 13 candidatas antes da escrita.
4. As ADRs e seu índice foram escritos com status, datas, relações e fontes. Os hashes foram conferidos com `git cat-file -e` e os caminhos no HEAD ou histórico da `main`; a revisão também comparou relações e diagrama.
5. O HLD e os C4 foram feitos a partir do código atual, sem presumir que o Compose local seja produção. Os três diagramas passaram por `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`, com PlantUML 1.2026.10 e código 0. A aplicação não foi executada.
6. Este README foi escrito por último. Os commits foram adicionados sobre o histórico do base, sem rebase, squash ou force push.

## Prompts usados

Trechos resumidos dos pedidos reais desta condução; a indicação de resumo não altera suas restrições.

**Exploração e inventário — resumo do pedido inicial:**

```text
Sem escrever ADR, HLD, C4 ou README ainda. Sem commit, sem push, sem tocar em
código, configuração, testes ou rastros.

Leia contexto/LEIA-ME.md primeiro, depois todos os rastros. Faça a linha do
tempo por ano, o mapa do sistema no HEAD e a lista de decisões candidatas,
com hashes, caminhos, motivos e alternativas das fontes. Separe provado de
plausível sem prova e Needs Input. Registre divergências e proponha entre 8 e
16 ADRs. Confira hashes com git cat-file -e e caminhos no HEAD ou histórico.
```

**Escrita das ADRs — resumo do pedido da etapa 2:**

```text
Só docs/adrs/. Escreva as 13 ADRs aprovadas, em ordem cronológica, e o índice.
Use MADR, status e data, contexto, opções, decisão e consequências positivas
e negativas. Todo motivo, alternativa e consequência deve ter fonte; o que
não estiver nas fontes fica como Needs Input. Registre as divergências e
relações nos dois sentidos quando houver substituição ou emenda.

Confira hashes, caminhos, metadados, seções, relações e escopo do diff.
Sem commit ou push até autorização.
```

## Omissões da IA detectadas e corrigidas

1. **ADR-003 — proposta de trava.** A primeira versão mencionou `withoutOverlapping` como alternativa isolada, mas omitiu que Rafael também propôs incluí-lo junto à retirada do envio do comando. A evidência que denunciou a omissão foi [Slack de arquitetura, 11/02/2020](contexto/slack/arquitetura.md). A [ADR-003](docs/adrs/ADR-003-redis-e-worker-para-lembretes.md) foi corrigida para distinguir o plano relatado da comprovação de sua implantação. A revisão também acrescentou às ADRs as ressalvas sobre [token por dispositivo](docs/adrs/ADR-006-sanctum-e-token-por-dispositivo.md), confrontado com o [controller de autenticação](app/Http/Controllers/Api/V1/AuthController.php), e sobre [fallback](docs/adrs/ADR-013-whatsapp-com-fallback-sms-e-consentimento.md), confrontado com [CanalComFallback](app/Lembretes/CanalComFallback.php).
2. **C3 — anexos e observabilidade.** A primeira versão omitiu o acesso direto do navegador à URL temporária e não representou o tratamento de exceções nos processos separados de worker e scheduler. A revisão confrontou o diagrama com [AnexoController](app/Http/Controllers/AnexoController.php), [Handler](app/Exceptions/Handler.php) e [Compose](docker-compose.yml); o [C3](docs/c4/horalis-c3.puml) foi corrigido. Foram omissões de documentação, não demonstrações de falhas operacionais.

## Navegação e leitura sugerida

1. Comece pelo [índice das ADRs](docs/adrs/README.md): linha do tempo das 13 decisões, relações e candidatos avaliados que ficaram de fora.
2. Leia as ADRs a partir do índice, seguindo as evidências e os links de substituição, emenda e dependência.
3. Consulte o [HLD](docs/HLD.md) para o retrato do HEAD, suas interfaces, limitações de observabilidade e riscos.
4. Abra os diagramas PlantUML: [C1 — contexto](docs/c4/horalis-c1.puml), [C2 — containers](docs/c4/horalis-c2.puml) e [C3 — componentes](docs/c4/horalis-c3.puml). O C2 mostra a topologia local definida no repositório.

## Lacunas que permanecem

- **AWS:** motivo, alternativas e data exata da deliberação não foram recuperados; a [ADR-007](docs/adrs/ADR-007-migracao-da-vps-para-aws.md) usa a data do relato de conclusão e marca o restante como Needs Input.
- **Criptografia:** não há comprovação encontrada de conversão integral dos dados de todos os schemas antes da unificação ([ADR-010](docs/adrs/ADR-010-criptografia-de-cpf-e-notas-clinicas.md), [ADR-011](docs/adrs/ADR-011-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Eventos e listeners:** a implementação existe, mas ficou fora do conjunto de ADRs por falta de fonte sobre a deliberação, não por presumir ausência de importância estrutural ([índice](docs/adrs/README.md)).
- **Produção atual:** os relatos de AWS são históricos e o Compose descreve desenvolvimento; o repositório não demonstra a topologia ou as integrações efetivamente ativas hoje em produção ([HLD](docs/HLD.md)).
