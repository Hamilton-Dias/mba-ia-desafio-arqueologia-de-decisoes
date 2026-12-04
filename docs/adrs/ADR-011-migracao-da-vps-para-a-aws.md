# ADR-011: Migração da VPS única para a AWS (RDS, ElastiCache e aplicação atrás de balanceador)

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input** (o registro só mostra Rafael Lima anunciando a conclusão e Thiago Fonseca, contratado depois, operando a infraestrutura)
- **Relações:** nenhuma declarada aqui (a [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) depends on esta)

## Contexto e problema

Até 2021 a produção rodava numa única VPS: nginx, PHP-FPM, PostgreSQL, Redis, worker e cron na mesma máquina, com deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`; ata do kickoff, seção 2). Em 2020-05-06 o disco da VPS chegou a 85% com dumps antigos de backup (Slack). Em 2020-02-12, ao discutir a fila, Rafael tinha dito que não abriria conta na AWS "só pra ter fila".

A decisão só aparece nas fontes depois de tomada: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (Rafael, Slack #arquitetura, 2021-06-07).

## Fatores de decisão

**Needs Input:** as fontes não dizem por que a empresa migrou para a AWS nem por que naquele momento. Não há ata, e-mail nem discussão no Slack. Falta saber: qual problema motivou a mudança (capacidade, disponibilidade, backups, crescimento de clínicas), quem decidiu e quando.

## Opções consideradas

**Needs Input:** as fontes não registram alternativas avaliadas (VPS maior, outro provedor de nuvem, outro modelo de hospedagem).

## Decisão

Mover a produção para a AWS, com Postgres gerenciado (RDS), Redis gerenciado (ElastiCache) e a aplicação e o worker em contêineres. A data adotada é a da mensagem de 2021-06-07 no Slack, o único rastro da decisão, que anuncia a migração concluída. O código mostra a preparação antes disso (`69b2887`, 2021-05-11, configuração para rodar atrás do balanceador: `TrustProxies` com `$proxies = '*'` e logs em `stderr`) e o fechamento depois (script de deploy da VPS removido em `cad4e26`, 2021-06-08; scheduler em contêiner próprio em `d93c79b`, 2021-06-15). **Needs Input:** a data em que a decisão foi de fato tomada, que as fontes não registram.

## Consequências

### Positivas

- Permitiu a segunda instância da aplicação atrás do balanceador (Slack, 2021-08-10) depois de resolver anexos e sessões ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](ADR-013-sessoes-no-redis.md)).
- Banco com criptografia de disco no serviço gerenciado (e-mail da DPO, 2022-05-03).

### Negativas

- A segunda instância expôs o estado local da aplicação: anexos em disco e sessões em arquivo quebraram ao alternar instância (Slack, 2021-08-10).
- O limite de conexões do RDS virou preocupação e pesou contra a opção "um banco por clínica" em 2022 (ata de 2022-05-20).
- **Needs Input:** as fontes não registram custo nem outras desvantagens avaliadas.

## Evidências

- Commits: `69b2887` (configuração para rodar atrás do load balancer, 2021-05-11), `cad4e26` (remove script de deploy da VPS, 2021-06-08), `d93c79b` (scheduler em contêiner próprio, 2021-06-15), `3f8c39d` (rota de health check, 2021-06-22).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` (existiu até `cad4e26`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07, 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da infraestrutura"); `docs/ARQUITETURA.md` ("Infraestrutura").
