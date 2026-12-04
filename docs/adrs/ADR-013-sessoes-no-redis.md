# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (com Thiago Fonseca e Juliana Prado)
- **Relações:** depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Com a segunda instância atrás do balanceador, usuários do painel eram deslogados "do nada": a sessão ficava em arquivo (`storage/framework/sessions`, padrão do Laravel, descrito em `docs/ARQUITETURA.md`), e trocar de instância perdia a sessão (Slack, 2021-08-10).

## Fatores de decisão

- Sessão visível para qualquer instância.
- Reaproveitar o Redis que já existia ("a gente já tem no ElastiCache"), introduzido para a fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

## Opções consideradas

1. Manter uma instância só (paliativo adotado em 2021-08-10).
2. Sessão no Redis.

**Needs Input:** as fontes não citam outras opções (sessão no banco, afinidade de sessão no balanceador) nem se foram consideradas.

## Decisão

Opção 2: "no mesmo movimento a sessão vai pro Redis [...] sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). O commit também passou o cache para o Redis.

## Consequências

### Positivas

- Usuários deixaram de perder a sessão ao trocar de instância; duas instâncias de volta em 2021-08-18.
- O lock contra lembrete duplicado (`Cache::add`) passa a ser compartilhado entre processos.

### Negativas

- O Redis passa a ser crítico também para o login: se cair, além da fila, o painel perde as sessões.

## Evidências

- Commits: `4e96d46` (sessões no redis, 2021-08-17).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18); `docs/ARQUITETURA.md` ("Autenticação").
