# HLD: Horalis no estado atual

> Retrato da Horalis como ela está no HEAD do repositório (último commit de código: `989d7cc`, 2025-11-18), conferido no código. Onde o repositório não mostra a produção (ele só tem o ambiente de desenvolvimento), a fonte é o rastro mais recente que a descreve, citado no texto. As escolhas com ADR vigente linkam a ADR; o histórico das decisões está no [índice de ADRs](adrs/README.md).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas (900 clínicas ativas em 2025-02, segundo `contexto/slack/geral.md`). Tecnicamente, o sistema precisa:

- permitir que a equipe da clínica (admin, recepção, profissional) gerencie agenda, pacientes, agendamentos, anexos e lista de espera por um painel web;
- oferecer ao app do paciente uma API estável para ver horários livres, marcar, reagendar, listar e cancelar agendamentos, sem quebrar versões antigas do app instaladas;
- enviar lembretes automáticos de consulta, com antecedência de até 24 horas, por WhatsApp com fallback para SMS;
- manter os dados de cada clínica isolados das demais e proteger dados sensíveis de saúde (LGPD);
- permitir deploy de mudanças de banco em tempo independente do número de clínicas.

## 2. Arquitetura geral

Monólito Laravel 10 sobre PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)), com duas portas de entrada no mesmo código: o painel em Blade (rotas web, sessão) e a API REST `/api/v1` (rotas api, token Sanctum) ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md), [ADR-010](adrs/ADR-010-sanctum-com-token-opaco-por-dispositivo.md)). A mesma imagem roda em três papéis: aplicação web (PHP-FPM atrás do nginx), worker de fila e scheduler.

Multi-tenancy em schema único: todas as tabelas da clínica têm `tenant_id`, filtrado por escopo global ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

```
navegador (equipe) ──HTTPS──> balanceador ──> nginx ──FastCGI──> app (PHP-FPM, Laravel)
app do paciente ────HTTPS/JSON /api/v1──┘                          │
                                                                   ├── SQL ──> PostgreSQL (RDS)
                                                                   ├── RESP ─> Redis (ElastiCache): fila, sessão, cache
                                                                   └── HTTPS ─> S3 (anexos)
scheduler (schedule:work) ── lembretes:enfileirar a cada 10 min ──> Redis (fila notificacoes)
worker (queue:work) ── consome notificacoes ──> WhatsApp Cloud API (Meta) ──falha/sem aceite──> Twilio (SMS)
navegador ──HTTPS (URL pré-assinada)──> S3
app, worker ──HTTPS──> Sentry
```

**Implantação.** Produção na AWS desde 2021 ([ADR-011](adrs/ADR-011-migracao-da-vps-para-a-aws.md)): Postgres gerenciado (RDS), Redis gerenciado (ElastiCache), S3 para anexos, duas instâncias da aplicação atrás de um balanceador e um contêiner de worker (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura"; `contexto/slack/arquitetura.md`, 2021-08-18). No desenvolvimento, o `docker-compose.yml` sobe `nginx`, `app`, `worker`, `scheduler`, `postgres` (16), `redis` (7.2) e `s3` (s3mock, substituto local do S3); o `app` roda migrations e seed na primeira subida (`docker/entrypoint.sh`).

**Needs Input (produção hoje):** o repositório não descreve a produção atual. Não há registro de como o scheduler roda em produção (no compose é um contêiner com `schedule:work`, desde `d93c79b`), de quantas instâncias existem hoje nem da pipeline de deploy atual.

## 3. Componentes

### Containers (processos e serviços)

| Container | Tecnologia | Responsabilidade |
|-----------|------------|------------------|
| Proxy web | nginx 1.27 (`docker/nginx/default.conf`) | Serve `public/` e repassa PHP ao `app:9000` por FastCGI; gzip (`239b90b`). |
| Aplicação web | PHP 8.2-FPM, Laravel 10 (`docker/Dockerfile`) | Painel Blade, API `/api/v1`, upload de anexos, `/health`. |
| Worker | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Executa os jobs de lembrete ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). |
| Scheduler | mesma imagem, `php artisan schedule:work` | Dispara `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`). |
| Banco | PostgreSQL (RDS em produção; 16 no compose) | Dados de todas as clínicas em schema único ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Redis | Redis (ElastiCache em produção; 7.2 no compose) | Fila (`notificacoes`, `default`), sessões e cache ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)). |
| Armazenamento de objetos | Amazon S3 (s3mock no compose) | Anexos dos agendamentos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |

### Componentes da aplicação (Laravel)

| Componente | Onde | Papel |
|------------|------|-------|
| Autenticação do painel | `app/Http/Controllers/Auth/LoginController.php` | Login por e-mail e senha da equipe, sessão no Redis. |
| Controllers do painel | `app/Http/Controllers/*Controller.php` | Agenda, agendamentos, pacientes, profissionais, lista de espera, anexos. Views em `resources/views`. |
| API v1 | `app/Http/Controllers/Api/V1/` e `app/Http/Resources/AgendamentoResource.php` | Token, horários livres, agendamentos do paciente. |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/` | Descobre a clínica pelo usuário ou paciente autenticado, guarda em `TenantContext` e aplica `TenantScope` nos models com `BelongsToTenant`. |
| Agenda / disponibilidade | `app/Agenda/Disponibilidade.php` | Calcula horários livres considerando disponibilidades, bloqueios, feriados (`config/feriados.php`) e agendamentos; usado pelo painel e pela API (`8cd4f7d`). |
| Models | `app/Models/` | Tenant, User, Profissional, Servico, Disponibilidade, Bloqueio, Paciente, Agendamento, Anexo, ListaEspera. |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` | Cifra `cpf` e `notas_clinicas`; HMAC-SHA256 do CPF para busca ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)). |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera URL temporária de 10 minutos. |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleção, enfileiramento e envio pela cadeia de canais `CanalComFallback` montada por `FabricaDeCanais` ([ADR-007](adrs/ADR-007-interface-canallembrete-para-canais-de-lembrete.md), [ADR-008](adrs/ADR-008-sms-via-twilio-como-canal-de-lembrete.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Registra mudanças de status no log e marca entradas da lista de espera como avisadas quando um horário é cancelado. |
| Comandos operacionais | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas`, e o comando de conversão de dados para criptografia. |

## 4. Fluxo de requisição

### 4.1 Painel (recepção marca uma consulta)

1. O navegador envia `POST /agendamentos` ao balanceador; o nginx repassa ao PHP-FPM.
2. Middleware `web`: cookies cifrados, sessão (Redis), CSRF; depois `auth` e `tenant`.
3. `IdentificarTenant` carrega o `Tenant` do usuário e o guarda no `TenantContext`; a partir daí os models com `BelongsToTenant` filtram e preenchem `tenant_id`.
4. `AgendamentoController` valida, consulta a disponibilidade (`app/Agenda/Disponibilidade.php`), grava no Postgres e responde com a view Blade.
5. Mudança de status dispara `AgendamentoStatusAlterado`; os listeners registram no log e, em cancelamento, marcam a lista de espera.

### 4.2 API (paciente marca pelo app)

1. `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e nome do dispositivo; a resposta traz um token Bearer (Sanctum).
2. Chamadas seguintes passam por `throttle:api`, `auth:sanctum` e `tenant`; a clínica vem do paciente dono do token (`9356b12`).
3. `POST /api/v1/agendamentos` abre transação, confere o horário e devolve 201, ou 409 se o horário foi ocupado no meio tempo (`7be0a67`). Com `reagendar_de`, cancela o agendamento anterior do mesmo paciente.

### 4.3 Lembretes

1. O scheduler roda `lembretes:enfileirar` a cada 10 minutos.
2. Para cada clínica, calcula o "agora" no fuso da clínica (`Tenant::agora()`, hotfix `81c9949`) e seleciona agendamentos agendados ou confirmados das próximas 24 horas sem `lembrete_enviado_em`.
3. Para cada um, `Cache::add` cria uma trava de 1 hora e despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
4. O worker executa o job (timeout 30 s, 3 tentativas, backoff de 30, 120 e 300 s, `83763e2`): tenta WhatsApp (se o paciente aceitou), cai para SMS em caso de recusa ou falha e grava `lembrete_enviado_em`.

### 4.4 Anexos

Upload: `POST /agendamentos/{id}/anexos` grava no S3 em `tenants/{tenant}/agendamentos/{id}/{uuid}`. Download: `GET /anexos/{id}` confere login e tenant e redireciona para uma URL pré-assinada válida por 10 minutos; o navegador baixa direto do S3.

## 5. Modelo de dados

Schema único no PostgreSQL ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Tabelas da clínica com `tenant_id` (migration `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`):

| Tabela | Conteúdo principal |
|--------|--------------------|
| `tenants` | Clínica: nome, slug, timezone. |
| `users` | Equipe da clínica: nome, e-mail, senha, `papel` (admin, recepção, profissional), `tenant_id`. |
| `profissionais`, `servicos` | Quem atende e o que é atendido (com duração). |
| `disponibilidades`, `bloqueios` | Faixas semanais de atendimento e períodos bloqueados (com `data_fim`). |
| `pacientes` | Nome, telefone, e-mail, nascimento, `cpf` cifrado, `cpf_hash`, `senha` do app, `aceita_whatsapp`. |
| `agendamentos` | Paciente, profissional, serviço, início, fim, status (agendado, confirmado, cancelado, faltou, realizado), `convenio`, `link_teleconsulta`, `notas_clinicas` cifradas, `lembrete_enviado_em`. |
| `anexos` | Caminho no S3, nome original, tipo, tamanho. |
| `lista_espera` | Paciente, profissional opcional, data desejada, `avisado_em`. |
| `personal_access_tokens` | Tokens Sanctum dos pacientes. |
| `failed_jobs`, `password_resets` | Tabelas de infraestrutura do Laravel. |

Fora do banco: arquivos de anexo no S3; fila, sessões e cache no Redis.

## 6. Interfaces públicas

**Painel web** (`routes/web.php`, sessão + CSRF): `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera`.

**API v1** (`routes/api.php`, JSON, Bearer Sanctum, [ADR-009](adrs/ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)):

| Método e rota | Uso |
|---------------|-----|
| `POST /api/v1/auth/token` | Login do paciente (e-mail, senha, clínica, dispositivo). |
| `GET /api/v1/horarios` | Horários livres de um profissional e serviço numa data. |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, paginados (20). |
| `POST /api/v1/agendamentos` | Marcar ou reagendar (`reagendar_de`); 409 em conflito. |
| `DELETE /api/v1/agendamentos/{id}` | Cancelar; 404 para agendamento de outro paciente (`c982411`). |

**Operação:** `GET /health` (`{"status":"ok"}`), para o balanceador.

**Integrações de saída:** WhatsApp Cloud API da Meta (`graph.facebook.com`, template `lembrete_consulta`), Twilio (`api.twilio.com`, SMS), Amazon S3, Sentry.

## 7. Escalabilidade

- **Aplicação sem estado local:** sessões e cache no Redis e anexos no S3 permitem várias instâncias atrás do balanceador ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](adrs/ADR-013-sessoes-no-redis.md)).
- **Trabalho assíncrono:** o envio de lembretes sai da requisição e do comando agendado e vai para workers, que podem ser escalados à parte ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- **Banco:** uma instância de Postgres com schema único; migrations rodam uma vez, independentemente do número de clínicas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). O banco é o ponto central de escala: todas as clínicas dividem as mesmas tabelas.
- **Limites conhecidos:** `lembretes:enfileirar` percorre todas as clínicas sequencialmente a cada 10 minutos; a busca de pacientes é feita no banco (avaliação de 2023: "a busca de hoje no banco dá conta", Slack #geral, 2023-06-06).

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id` aplicado pelo middleware `tenant` e coberto por testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados pela aplicação (cast `encrypted`, chave `APP_KEY`); busca por CPF via HMAC-SHA256 com `CPF_HASH_KEY` ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)); criptografia de disco no banco gerenciado.
- **Autenticação:** equipe por sessão (Redis); pacientes por token opaco Sanctum, revogável ([ADR-010](adrs/ADR-010-sanctum-com-token-opaco-por-dispositivo.md)); senhas com hash.
- **Anexos:** bucket sem acesso público, download só por URL pré-assinada de 10 minutos, upload limitado a 10 MB e a pdf, jpg, jpeg, png e txt ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).
- **Borda:** CSRF no painel, `throttle:api` na API, `TrustProxies` para o balanceador.

## 9. Observabilidade

- **Erros:** Sentry (pacote sentry-laravel 4, `config/sentry.php`, captura em `app/Exceptions/Handler.php`). O postmortem de 2022 registra alerta de volume por erro.
- **Logs:** canal `stderr` no ambiente de contêiner (`.env.example`); logs estruturados de mudança de status, avisos da lista de espera e falhas por canal de lembrete.
- **Saúde:** `GET /health` (`3f8c39d`).
- **Fila:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Relatório:** `php artisan relatorios:faltas {clinica} --mes=AAAA-MM`, taxa de faltas por profissional.
- Não há métricas de aplicação nem tracing configurados no repositório (`SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`).

## 10. Riscos

Riscos e problemas observados no código e nos rastros. Não são decisões registradas; ficam aqui para quem for mexer no sistema.

1. **Isolamento depende da aplicação.** Qualquer consulta fora do escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) ignora o `tenant_id`. O `TenantScope` não filtra quando não há tenant no contexto. Hoje há `DB::table` em `app/Console/Commands/CriptografarDadosPacientes.php` e `DB::raw` em `app/Console/Commands/RelatorioFaltas.php` (este filtra `tenant_id` explicitamente).
2. **Job de lembrete sem tenant no contexto.** A ata de 2022-05-20 previa o `tenant_id` no payload dos jobs; `EnviarLembreteAgendamento` recebe só o id do agendamento e não define tenant, então roda sem escopo de tenant. Funciona porque busca por id, mas qualquer consulta nova dentro do job enxergaria todas as clínicas.
3. **Papéis não aplicados.** `users.papel` existe (admin, recepção, profissional), mas o código não tem autorização por papel (nenhum Gate ou policy); o papel só aparece no layout.
4. **Tokens da API sem expiração** (`'expiration' => null` em `config/sanctum.php`): um token de celular perdido vale até ser revogado manualmente.
5. **Redis é ponto único** para fila, sessões e cache: uma falha derruba login do painel e lembretes ao mesmo tempo.
6. **Dependência de provedores externos** para lembretes (Meta e Twilio). Falha nos dois lança `FalhaNoEnvioDoLembrete` e o job é retentado; depois de 3 tentativas o lembrete se perde em `failed_jobs`.
7. **Lista de espera não notifica ninguém.** `AvisarListaEspera` só grava `avisado_em` e escreve no log; não há envio ao paciente. As fontes não dizem se o aviso é feito por fora (Needs Input).
8. **Chaves de criptografia:** perder ou trocar `APP_KEY` ou `CPF_HASH_KEY` torna CPF e notas ilegíveis ou a busca por CPF inútil, sem procedimento de rotação no repositório. O `.env.example` traz uma `CPF_HASH_KEY` fixa de desenvolvimento.
9. **Documentação desatualizada no repositório.** `docs/ARQUITETURA.md` (2019) ainda descreve schema por clínica, `tenants:migrate`, lembretes síncronos por e-mail, anexos em disco local, sessão em arquivo, VPS única e MailHog. Tudo isso deixou de existir; este HLD e as ADRs são a referência atual.
10. **Configuração legada de e-mail.** `config/mail.php` e `MAIL_*` no `.env.example` continuam, mas nenhum fluxo envia e-mail desde a remoção do `EmailCanal` (`5b4aca3`); recuperação de senha da equipe não tem rota.
11. **Contrato da API fora do repositório.** A especificação ficava num workspace do Postman (Slack, 2021-02-22 e 2022-01-19); não há OpenAPI no código.
12. **Falta de rastro de produção.** Não há infraestrutura como código nem pipeline no repositório; o desenho de produção vem de rastros de 2021 a 2024.
