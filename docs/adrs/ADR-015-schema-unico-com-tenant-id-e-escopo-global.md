# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica-no-banco.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)

## Contexto e problema

Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas e as clínicas ainda não migradas ficaram com erro 500 no painel e no app ([ADR-003](ADR-003-um-schema-por-clinica-no-banco.md); `docs/postmortems/2022-04-12-deploy-travado.md`). O postmortem abriu a ação "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 listou dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380, previsão de passar de 600 até o fim de 2023);
2. durante o deploy há estado misto, com parte das clínicas no schema novo e parte no antigo.

## Fatores de decisão

- Migration com tempo independente do número de clínicas.
- Fim do estado misto no deploy.
- Isolamento entre clínicas mantido por outros meios (testes e criptografia de campos, [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).
- Segurança do time para operar a solução.

## Opções consideradas

1. **(a)** Manter um schema por clínica, rodando as migrations em paralelo (protótipo da Juliana: de 5h30 para cerca de 50 minutos com 8 processos).
2. **(b)** Um banco por clínica.
3. **(c)** Schema único com Row Level Security (RLS) do Postgres.
4. **(d)** Schema único com coluna `tenant_id` e escopo global na aplicação.

## Decisão

Opção (d): todas as tabelas da clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant da requisição; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal. "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto."

- (a) descartada: "só reduz o tempo; não muda a natureza do problema"; o estado misto continua e o paralelismo é limitado pela carga do banco.
- (b) descartada: "piora o problema de migração" e complica custo e gestão de conexões, com o limite de conexões do RDS "já uma preocupação".
- (c) descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão de outra clínica) e "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Condição registrada na ata: a unificação só começa com a criptografia de campos em produção e os dados convertidos ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)). A janela de migração em produção foi concluída num sábado, com "contagens batendo em todas as tabelas" (Slack, 2022-06-27), e o schema por clínica foi removido do código em `827b1b7` (2022-06-28).

### Divergência entre as fontes sobre o motivo

- **Ata de 2022-05-20 (adotada):** o motivo é o deploy (tempo de migration e estado misto). A economia de RDS foi citada pelo Thiago como "efeito colateral bem-vindo" e a ata registra em negrito: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **Slack #geral, 2023-10-17:** Helena, montando a apresentação para o conselho, afirma que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

Adotamos a ata porque é o registro feito no dia da decisão, pelas cinco pessoas que decidiram, com as opções e os critérios explícitos, e porque ela antecipa e rejeita por escrito a leitura de economia. A mensagem de 2023 foi escrita de memória, 17 meses depois, por quem não estava na reunião; a resposta do Thiago confirma que a conta caiu, não que esse foi o motivo. As duas fontes são compatíveis quanto ao efeito (o custo caiu) e divergem só quanto ao porquê.

## Consequências

### Positivas

- Uma migration roda uma vez para todas as clínicas; sem estado misto no deploy.
- Menos conexões e metadados no banco; a conta de infraestrutura caiu (Slack #geral, 2023-10-17), como efeito colateral.
- Testes de isolamento entre clínicas na suíte (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), como pediram a ata e a DPO.

### Negativas

- O isolamento passa a depender da aplicação: uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A ata pediu revisão obrigatória desses usos.
- O escopo só filtra quando há tenant no contexto (`TenantScope` não filtra se `TenantContext` estiver vazio), o que inclui comandos e jobs.
- **Divergência entre ata e código:** a ata previa que "os jobs carregam o `tenant_id` no payload"; no `827b1b7` o `EnviarLembreteAgendamento` passou a receber só o id do agendamento, e no HEAD não define tenant no contexto. As fontes não explicam a mudança. **Needs Input:** se foi intencional.
- A reescrita do `lembretes:enfileirar` na unificação introduziu a comparação de horário em UTC que fez lembretes saírem 3 horas adiantados até o hotfix `81c9949` (Slack #geral, 2022-11-08).

## Evidências

- Commits: `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento), `827b1b7` (remove schema por clínica), `9356b12` (API identifica o tenant pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `app/Console/Commands/UnificarSchemas.php` (existiu até `d7a7363`).
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27); `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
