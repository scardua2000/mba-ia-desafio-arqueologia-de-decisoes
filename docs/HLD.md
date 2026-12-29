# HLD — Horalis no HEAD

Este documento descreve o código e a configuração de exemplo no commit-base `683762f`. Não comprova o estado da infraestrutura ou da configuração de produção. O [índice de decisões](adrs/README.md) registra o histórico e as lacunas; os diagramas [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml) e [C3](c4/horalis-c3.puml) complementam este retrato.

## 1. Objetivo técnico

Oferecer a clínicas um painel de agendamento e uma API para o aplicativo do paciente, com lembretes e anexos. A aplicação é um monólito PHP 8.2/Laravel 10 com painel Blade; o código do aplicativo móvel não está neste repositório. A escolha inicial está na [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md). Fontes: `composer.json`, `docker/Dockerfile`, `routes/web.php` e `routes/api.php`.

## 2. Arquitetura geral

O Compose define **ambiente local**, não a implantação de produção. No exemplo, o navegador ou cliente do app acessa o nginx por HTTP; o nginx encaminha PHP-FPM por FastCGI. A aplicação usa PostgreSQL, Redis e API S3 compatível. Processos separados executam worker e scheduler, usando a mesma imagem da aplicação (`docker-compose.yml`, `docker/nginx/default.conf`, `.env.example`).

O código suporta WhatsApp Cloud API, Twilio, S3 compatível e Sentry, sujeitos à configuração; isso não comprova serviços efetivamente ativos em produção (`config/lembretes.php`, `config/filesystems.php`, `config/sentry.php`). O relato de migração para AWS é histórico, não prova a topologia atual ([ADR-007](adrs/ADR-007-migracao-da-vps-para-aws.md)).

## 3. Componentes

| Serviço definido no Compose | Função |
|---|---|
| `nginx` | Expõe HTTP local na porta 8080, serve arquivos públicos e encaminha PHP ao app. |
| `app` | PHP-FPM com controllers, Blade, API, agenda, tenancy, modelos, criptografia e anexos. |
| `worker` | Executa `queue:work redis` nas filas `notificacoes,default`. |
| `scheduler` | Executa `schedule:work`; agenda o enfileiramento de lembretes. |
| `postgres` | PostgreSQL 16 com volume para dados e banco de testes separado. |
| `redis` | Redis 7; a configuração de exemplo o usa para fila, cache e sessões. |
| `s3` | S3Mock local, com bucket inicial de anexos e porta 9090. |

Fontes: `docker-compose.yml`, `docker/Dockerfile`, `docker/postgres/criar-banco-testes.sql` e `.env.example`. O C2 mostra os sete serviços; o C3 distingue os componentes web dos processos worker e scheduler, que executam código da mesma imagem em containers separados. No Compose, apenas o PostgreSQL tem volume de dados declarado; Redis e S3Mock não têm volume declarado.

Na inicialização do app local, o entrypoint aguarda o banco, executa migrations e seed e cria o arquivo de prontidão; worker e scheduler aguardam o app saudável (`docker/entrypoint.sh`, `docker-compose.yml`).

No app, `app/Agenda/Disponibilidade.php` calcula horários e conflitos; `app/Tenancy/` mantém o contexto e o escopo; `app/Anexos/ArmazenamentoAnexos.php` grava objetos e gera URLs; controllers e models implementam os fluxos. `app/Providers/EventServiceProvider.php` conecta mudanças de status aos listeners. A separação de fila e worker consta na [ADR-003](adrs/ADR-003-redis-e-worker-para-lembretes.md).

## 4. Fluxo de requisição

1. A equipe usa o painel pelo navegador; o paciente usa um app externo que chama a API. O nginx encaminha as requisições PHP ao Laravel (`docker/nginx/default.conf`).
2. O painel autentica por sessão; rotas protegidas usam `auth` e `tenant`. Na API, o token é emitido a partir de clínica, e-mail e senha; rotas protegidas executam `auth:sanctum` e depois `tenant`. O middleware obtém a clínica do usuário autenticado (`routes/web.php`, `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Middleware/IdentificarTenant.php`; [ADR-006](adrs/ADR-006-sanctum-e-token-por-dispositivo.md)).
3. Controllers consultam modelos Eloquent e disponibilidade; o escopo filtra `tenant_id` quando há contexto ativo. O acesso compartilhado é a escolha da [ADR-011](adrs/ADR-011-schema-unico-com-tenant-id-e-escopo-global.md) (`app/Tenancy/TenantScope.php`).
4. Para anexos, o app grava no disco S3 e metadados no banco; download autenticado retorna redirecionamento para URL temporária de dez minutos ([ADR-008](adrs/ADR-008-anexos-em-s3-com-url-temporaria.md); `app/Http/Controllers/AnexoController.php`, `app/Anexos/ArmazenamentoAnexos.php`). O cliente usa a URL para acessar o endpoint configurado de objetos.
5. O scheduler executa `lembretes:enfileirar` a cada dez minutos, com `withoutOverlapping`; o comando consulta agendamentos por clínica, usa cache para deduplicar e despacha jobs. O worker consome Redis, consulta o banco e usa a cadeia WhatsApp/SMS ([ADR-003](adrs/ADR-003-redis-e-worker-para-lembretes.md), [ADR-013](adrs/ADR-013-whatsapp-com-fallback-sms-e-consentimento.md); `app/Console/Kernel.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`).

## 5. Modelo de dados

- `Tenant` representa a clínica; `User` pertence à clínica e tem papel. Entidades clínicas usam `tenant_id` e a trait de escopo (`app/Models/Tenant.php`, `app/Models/User.php`, `app/Tenancy/BelongsToTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`).
- `Paciente`, `Profissional`, `Servico`, `Disponibilidade` e `Bloqueio` apoiam a agenda. `Agendamento` referencia paciente, profissional e serviço, com início, fim, status e anexos; `ListaEspera` referencia paciente e pode referenciar profissional e serviço (`app/Models/Agendamento.php`, `app/Models/ListaEspera.php`, `database/migrations/2019_04_18_171000_create_agendamentos_table.php`, `database/migrations/2023_08_08_152000_create_lista_espera_table.php`).
- CPF de paciente e notas clínicas do agendamento usam casts criptografados; a busca por CPF usa hash com chave ([ADR-010](adrs/ADR-010-criptografia-de-cpf-e-notas-clinicas.md); `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`). Tokens Sanctum têm armazenamento próprio (`database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`).

## 6. Interfaces públicas

O painel disponibiliza `GET /health`, `GET` e `POST /login`, `POST /logout`; após autenticação e identificação do tenant: `GET /`, `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais` e `GET /lista-espera` (`routes/web.php`).

A API REST é versionada na URL ([ADR-005](adrs/ADR-005-api-rest-versionada-na-url.md); `app/Providers/RouteServiceProvider.php`, `routes/api.php`):

| Método e rota | Acesso |
|---|---|
| `POST /api/v1/auth/token` | Emissão de token por clínica, e-mail e senha; dispositivo opcional. |
| `GET /api/v1/horarios` | Sanctum e tenant. |
| `GET /api/v1/agendamentos` | Sanctum e tenant; lista do paciente autenticado. |
| `POST /api/v1/agendamentos` | Sanctum e tenant; aceita reagendamento. |
| `DELETE /api/v1/agendamentos/{id}` | Sanctum e tenant; cancela agendamento do paciente autenticado. |

Os canais configuráveis usam chamadas HTTPS para WhatsApp Cloud API ou Twilio; ambos precisam de telefone e WhatsApp verifica aceite. O fallback tenta o próximo canal quando o anterior não aceita o paciente ou lança exceção, não provando fallback para falha posterior de entrega (`app/Lembretes/CanalComFallback.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`).

## 7. Escalabilidade

O código separa tarefas assíncronas do atendimento HTTP e utiliza Redis para filas; o Compose define um worker e um scheduler, sem comprovar quantidade em produção ([ADR-003](adrs/ADR-003-redis-e-worker-para-lembretes.md)). A configuração de exemplo compartilha sessões em Redis ([ADR-009](adrs/ADR-009-sessoes-compartilhadas-em-redis.md)) e usa armazenamento S3 compatível para anexos ([ADR-008](adrs/ADR-008-anexos-em-s3-com-url-temporaria.md)). A [ADR-011](adrs/ADR-011-schema-unico-com-tenant-id-e-escopo-global.md) registra a mudança de tenancy motivada por migrations demoradas; não é prova de capacidade, autoscaling ou disponibilidade atual. Fontes: `docker-compose.yml`, `.env.example`, `config/session.php` e `config/filesystems.php`.

## 8. Segurança

O middleware web inclui proteção CSRF e cookies criptografados; o login regenera a sessão e o logout a invalida (`app/Http/Kernel.php`, `app/Http/Controllers/Auth/LoginController.php`). A API usa Sanctum, middleware de tenant e limite de 60 requisições por minuto por usuário ou IP (`routes/api.php`, `app/Providers/RouteServiceProvider.php`; [ADR-006](adrs/ADR-006-sanctum-e-token-por-dispositivo.md)).

O acesso Eloquent é filtrado por tenant somente com contexto ativo; a criptografia de campos e hash de busca constam na [ADR-010](adrs/ADR-010-criptografia-de-cpf-e-notas-clinicas.md). Uploads são validados e downloads usam URL temporária (`app/Http/Controllers/AnexoController.php`, `app/Anexos/ArmazenamentoAnexos.php`). O exemplo local habilita `APP_DEBUG` e contém valores de desenvolvimento; não prova política, segredos ou configurações de produção (`.env.example`).

## 9. Observabilidade

Há rota `GET /health` que retorna estado estático, logs de mudanças de status e falhas de canais, e integração Sentry para exceções quando configurada (`routes/web.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Lembretes/CanalComFallback.php`, `app/Exceptions/Handler.php`, `config/sentry.php`). O healthcheck do Compose verifica um arquivo de prontidão do app, não a saúde contínua das dependências (`docker-compose.yml`, `docker/entrypoint.sh`). O repositório não comprova alertas, métricas ou níveis de serviço em produção.

## 10. Riscos e limites observáveis

- A ata previa `tenant_id` no payload dos jobs, mas o job atual recebe só `agendamentoId`; `TenantScope` não filtra sem contexto ativo. É divergência e risco de isolamento a investigar, não prova de vazamento (`contexto/atas/2022-05-20-reuniao-tenancy.md`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Tenancy/TenantScope.php`; [ADR-011](adrs/ADR-011-schema-unico-com-tenant-id-e-escopo-global.md)).
- O painel verifica conflito antes de criar agendamento sem o bloqueio transacional do profissional usado pela API; requisições concorrentes podem disputar o mesmo horário (`app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`).
- O listener de lista de espera marca `avisado_em` e escreve log sem enviar mensagem nesse código; não se deve tratar o registro como confirmação de notificação externa (`app/Listeners/AvisarListaEspera.php`).
- Com o driver `log`, o canal registra telefone e mensagem sem envio externo, enquanto o job registra `lembrete_enviado_em` após o retorno; isso não comprova entrega (`.env.example`, `app/Lembretes/Canais/LogCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`).
- Os exemplos e relatos históricos não provam topologia, réplicas, configurações, segurança operacional ou integrações atualmente ativas em produção. A aplicação não foi executada para este retrato.
