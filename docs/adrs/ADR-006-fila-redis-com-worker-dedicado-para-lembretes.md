# ADR-006: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)

## Contexto e problema

O comando síncrono `lembretes:enviar` ([ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md)) passou a levar até 14 minutos. Chamado pelo cron a cada 10 minutos, duas execuções pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes (Slack, 2020-02-11). O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde.

## Fatores de decisão

- Eliminar a duplicação **e** o atraso: `withoutOverlapping` sozinho "resolve a duplicação, não o tempo" (Juliana).
- Não aumentar a carga do Postgres, que "já fica apertado na VPS de tarde" (Rafael).
- Não criar dependência de um provedor de nuvem em que a empresa não estava.

## Opções consideradas

1. Apenas `withoutOverlapping` no agendamento do comando (paliativo).
2. Fila com driver `database`.
3. Fila no Amazon SQS.
4. Fila no Redis, com worker em contêiner separado.

## Decisão

Opção 4, com o `withoutOverlapping` entrando junto. O comando vira `lembretes:enfileirar`, que só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete na fila `notificacoes` (separada da `default` "pq vai ter outras coisas lá"). Um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

- Opção 1: descartada como solução, porque a execução seguinte só pula e os lembretes atrasam.
- Opção 2: descartada porque "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres", além da dúvida sobre em qual schema a tabela ficaria (ver [ADR-003](ADR-003-um-schema-por-clinica-no-banco.md)).
- Opção 3: descartada porque "a gente nem tá na aws"; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê". **Needs Input:** depois da ida para a AWS em 2021 ([ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)) as fontes não registram se o SQS foi revisto; a fila continuou no Redis (ElastiCache).

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e não houve mais reclamação de duplicado (Slack, 2020-02-17 e 2020-02-18).
- Os jobs ficaram no Redis durante o incidente de 2022-04-12 e puderam ser reprocessados com `queue:retry` (postmortem).
- O Redis passou a servir de base para outras necessidades, como sessões ([ADR-013](ADR-013-sessoes-no-redis.md)).

### Negativas

- Um serviço a mais (Redis) e um processo a mais (worker) para operar.
- Parâmetros de timeout e tentativas exigem coerência entre job, worker e `retry_after`. Em 2024-03-11 a combinação (job com 120 s e 5 tentativas, worker com 60 s) fez jobs voltarem para a fila depois de o SMS já ter saído; foi ajustada em `83763e2` (ver lista de candidatos sem ADR no [índice](README.md)).
- Jobs de clínicas com schema desatualizado falharam em massa durante o deploy de 2022-04-12 (postmortem).

## Evidências

- Commits: `e4cf1d5` (redis e worker no docker-compose, 2020-02-12), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`, com `withoutOverlapping`), `8142e75` (lock no cache contra duplicado), `6252025` (tabela de failed jobs).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18); `docs/postmortems/2022-04-12-deploy-travado.md`.
