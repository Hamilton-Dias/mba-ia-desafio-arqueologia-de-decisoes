# ADR-001: Monólito em PHP com Laravel e telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:** nenhuma declarada aqui (a [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md) relates to esta)

## Contexto e problema

O MVP da Horalis precisava entrar em produção em três meses (início de julho de 2019) para três clínicas parceiras, com agenda, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e relatório mensal. Era preciso escolher a stack e a forma de construir o sistema.

## Fatores de decisão

- Prazo de três meses, tratado como "inegociável" porque a mensalidade das parceiras começava em julho (ata do kickoff).
- O time (Rafael e Juliana) dominava PHP e Laravel.
- Telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica.
- Não havia espaço para manter dois projetos (API + front).

## Opções consideradas

1. Monólito PHP/Laravel com telas Blade renderizadas no servidor, sem front-end separado.
2. Back-end em Node com SPA em React.

## Decisão

Opção 1. Um único monólito Laravel com telas Blade. No mesmo dia do projeto inicial o front-end do skeleton (Vue, Sass, webpack) foi removido: "remove frontend do skeleton, vamos de blade puro".

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado". A ata registra que Rafael achou que "pode fazer sentido rever no futuro se houver app ou front mais rico".

## Consequências

### Positivas

- Um só projeto para construir, testar e publicar, sem build de JavaScript (`docs/ARQUITETURA.md`: "Não existe front-end separado nem build de JavaScript").
- O MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura).
- Quando o app do paciente surgiu em 2021, a API pôde morar no mesmo monólito ([ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)).

### Negativas

- Todo o código (painel, API, comandos, jobs) compartilha a mesma base e o mesmo ciclo de deploy; o worker e o scheduler rodam a mesma imagem da aplicação (`docker-compose.yml`).
- A ata não registra outras consequências negativas avaliadas na época. **Needs Input:** se o time considerou custos de manter um monólito à medida que o número de clínicas crescesse (o `docs/ARQUITETURA.md` de 2019 previa separar a agenda num microsserviço em 2020, o que não aconteceu e não tem registro de por que foi abandonado).

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8, 2019-04-01), `92b00f0` (remove frontend do skeleton, 2019-04-01), `5a498bb` (layout base do painel em Blade).
- Arquivos: `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, decisão e alternativa descartada); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
- Observação sobre a data: os commits `c5c258b` e `92b00f0` são de 2019-04-01, um dia antes da ata. A decisão foi registrada formalmente na reunião de 2019-04-02, data adotada aqui; o commit da véspera indica que a direção já estava encaminhada.
