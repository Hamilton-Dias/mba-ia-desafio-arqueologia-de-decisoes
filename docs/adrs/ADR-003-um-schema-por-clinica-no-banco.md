# ADR-003: Isolamento de dados com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado (com orientação do advogado da empresa)
- **Relações:**
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

## Fatores de decisão

- Orientação jurídica sobre dados sensíveis (LGPD).
- Evitar que uma consulta sem filtro mostre pacientes de outra clínica.

## Opções consideradas

1. Um schema por clínica (`clinica_<slug>`) no mesmo banco, com as mesmas tabelas.
2. Banco único com coluna `clinica_id` em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. O schema `public` guardava `tenants` e `users`; cada clínica tinha um schema `clinica_<slug>`. O middleware `DefinirSchemaTenant` trocava o `search_path` por requisição, as migrations da clínica ficavam em `database/migrations/tenant` e rodavam com `php artisan tenants:migrate`, e `php artisan tenants:criar` criava clínica, schema e admin.

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Consequências

### Positivas

- Uma consulta esquecida não enxergava outra clínica (`docs/ARQUITETURA.md`).

### Negativas

- Toda migration de tabela da clínica precisava rodar em cada schema; o tempo cresceu com o número de clínicas. Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 para as clínicas não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Deploy com estado misto: parte das clínicas no schema novo, parte no antigo.
- Exigiu ferramentas próprias (`tenants:migrate`, `tenants:criar`, progresso e log por schema em `6d40f5d`, `827eee1`, `d2bbdab`) e cuidados extras, como decidir em qual schema ficava a tabela `personal_access_tokens` da API (Slack, 2021-02-18).
- Essas consequências levaram à substituição por [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) em 2022; o schema por clínica foi removido em `827b1b7`.

## Evidências

- Commits: `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica e `search_path` no middleware), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `827b1b7` (remoção, 2022-06-28).
- Arquivos (existiram até `827b1b7`): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`; ainda no HEAD: `database/migrations/2019_05_06_140000_create_tenants_table.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md` ("Banco de dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14); `docs/postmortems/2022-04-12-deploy-travado.md`.
