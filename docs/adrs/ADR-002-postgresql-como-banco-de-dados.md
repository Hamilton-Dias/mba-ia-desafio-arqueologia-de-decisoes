# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma declarada aqui (a [ADR-003](ADR-003-um-schema-por-clinica-no-banco.md) depends on esta)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. A ata do kickoff lista o banco entre "outros pontos de stack", sem discussão.

## Fatores de decisão

**Needs Input:** as fontes não dizem por que PostgreSQL foi escolhido. A ata registra apenas "Banco: Postgres (o Rafael já deixou configurado)". Falta saber quais critérios pesaram (experiência do Rafael, recursos do Postgres como schemas, custo, suporte do provedor da VPS).

## Opções consideradas

**Needs Input:** nenhuma alternativa (MySQL, por exemplo) aparece nas atas, no Slack ou no documento de arquitetura. Falta saber se outras opções chegaram a ser avaliadas.

## Decisão

Usar PostgreSQL como banco único da aplicação. A configuração já vinha no projeto inicial (`DB_CONNECTION=pgsql` no `.env.example` e conexão padrão `pgsql` em `config/database.php`).

## Consequências

### Positivas

- O recurso de schemas do Postgres e o `search_path` tornaram viável o isolamento por clínica decidido no mesmo kickoff ([ADR-003](ADR-003-um-schema-por-clinica-no-banco.md)).
- Em 2021 o banco foi para o Postgres gerenciado da AWS (RDS) sem troca de motor ([ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)). O ambiente de desenvolvimento acompanhou as versões (13 em `ea99585`, 15 em `3962b4f`, 16 em `c83bd4a`).

### Negativas

- **Needs Input:** as fontes não registram desvantagens avaliadas na escolha.

## Evidências

- Commits: `c5c258b` (projeto inicial já com `pgsql`), `c83bd4a` (Postgres 16 no compose).
- Arquivos: `config/database.php`, `.env.example`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` ("O banco é PostgreSQL").
