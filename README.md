# Arqueologia de decisões da Horalis

Este fork reconstrói as decisões arquiteturais da Horalis (SaaS de agendamento para clínicas, no ar desde 2019) e o retrato da arquitetura de hoje a partir do código, do histórico do git e dos rastros deixados pela equipe. O enunciado original do desafio está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

Regra que guiou tudo: o que não tem prova não entra. Cada motivo, alternativa ou consequência das ADRs aponta para um commit, um arquivo ou um rastro. Onde as fontes não respondem, a ADR diz **Needs Input** e o que falta saber.

## Como navegar a entrega

| O quê | Onde |
|-------|------|
| Índice das ADRs: linha do tempo, grafo de relações em Mermaid e candidatos descartados pela regra dos 3 Es | [`docs/adrs/README.md`](docs/adrs/README.md) |
| 16 ADRs no formato MADR, de 2019 a 2023 | [`docs/adrs/`](docs/adrs/) (arquivos `ADR-NNN-*.md`) |
| HLD da Horalis no HEAD, com links para as ADRs vigentes e seção de riscos | [`docs/HLD.md`](docs/HLD.md) |
| C4 nível 1 (contexto), 2 (containers) e 3 (componentes da aplicação) | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`docs/c4/horalis-c2.puml`](docs/c4/horalis-c2.puml), [`docs/c4/horalis-c3.puml`](docs/c4/horalis-c3.puml) |

Ordem sugerida de leitura:

1. Este README, para entender como o trabalho foi feito e o que conferir.
2. O [índice das ADRs](docs/adrs/README.md): a linha do tempo dá a história do sistema em uma tela.
3. As ADRs na ordem da linha do tempo. As mais importantes para entender o sistema de hoje são a [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (multi-tenancy, com a divergência de motivos registrada), a [ADR-006](docs/adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) e a [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) (lembretes).
4. O [HLD](docs/HLD.md), que descreve o sistema de hoje e aponta para as ADRs vigentes.
5. Os diagramas C4, do nível 1 ao 3.

Para conferir os diagramas: `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` (termina com código 0). Para renderizar sem Graphviz instalado, `java -jar plantuml.jar -Playout=smetana -tpng "docs/c4/*.puml"`.

## Ferramentas de IA usadas e o papel de cada uma

Para ser transparente: a investigação e a redação foram feitas por um agente de IA (Claude), a partir do pedido que fiz num projeto do Claude. Este README também foi redigido pelo agente e descreve o que ele de fato fez nesta sessão.

| Ferramenta | Papel |
|------------|-------|
| **Claude Code (modelo Claude Opus 5.5), em sessão na nuvem dentro de um projeto do Claude** | Fez o trabalho de ponta a ponta: clonou o repositório completo, leu o `git log`, os diffs, o código e os rastros, mapeou as decisões, escreveu as ADRs, o índice, o HLD, os diagramas e este README, rodou as verificações e fez os commits por cima do histórico do base. |
| **PlantUML 1.2025.4 (jar oficial)** | Validação dos três diagramas com `-checkonly`, o mesmo comando do avaliador, e renderização em PNG (layout smetana) para conferir visualmente o C2. Não é IA, mas foi a prova de que os diagramas compilam. |
| **git** | Fonte primária e ferramenta de prova: `git log`, `git show`, `git log --diff-filter=D` para achar arquivos que existiram e sumiram, `git cat-file -e` para validar cada hash citado. |

Os plugins de ADR e C4 do marketplace do professor **não** foram usados. O enunciado avisava que o gerador de ADRs traduz status e a marcação Needs Input, usa outro formato de data e não cita commits, e que o gerador de C4 parte de um FDD que este repositório não tem. Em vez de corrigir a saída deles, o formato MADR com os campos exigidos foi escrito direto, e o C4 foi derivado do HLD já conferido no código.

## Como o trabalho foi organizado

1. **Clone completo e leitura dos rastros.** Clone sem `--depth` do base (163 commits, de 2019-04-01 a 2026-11-26). Leitura de `contexto/LEIA-ME.md` primeiro, como o enunciado pedia (ele avisa que o material é incompleto e escrito de memória), depois `docs/ARQUITETURA.md` (2019), as duas atas, o e-mail da DPO, o postmortem e os dois canais do Slack.
2. **Histórico inteiro de uma vez.** `git log --reverse` com data, autor e mensagem dos 163 commits, e a lista de arquivos removidos (`git log --diff-filter=D --name-only`). Isso mostrou o que existiu e deixou de existir (schema por clínica, `EnviarLembretes`, `EmailCanal`, scripts da VPS, MinIO, Meilisearch).
3. **Cruzamento rastro × commit.** Para cada assunto discutido no Slack ou nas atas, achei os commits que o implementam e li os diffs relevantes (`git show`). Daí saiu uma lista de cerca de 30 candidatos.
4. **Triagem pela regra dos 3 Es.** Cada candidato foi classificado em ADR ou descarte. 16 viraram ADR; 11 descartes ficaram documentados no índice com evidência e justificativa.
5. **Leitura do HEAD.** Rotas, middlewares, models, migrations, configuração, `docker-compose.yml`, Dockerfile, nginx, jobs e canais de lembrete, para separar o que ainda existe do que só aparece em rastros antigos.
6. **ADRs e índice**, em ordem cronológica, com um script que extrai todo hash e caminho entre crases e confere cada um com `git cat-file -e` e `git log main -- <caminho>`.
7. **HLD**, escrito a partir do HEAD, com as ADRs vigentes linkadas e os riscos encontrados.
8. **C4** nos níveis 1, 2 e 3, validados com `-checkonly` logo após o primeiro nível, como o enunciado recomendava.
9. **README** e verificação final das restrições (`git merge-base --is-ancestor` e o `git diff --stat` fora das pastas permitidas).

## Prompts

O primeiro prompt foi o meu pedido no projeto, com o enunciado completo colado. O trecho que define a tarefa:

```text
mais um desafio:

Desafio referente ao módulo Design Docs com IA.
Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA
[...]
O desafio cabe em uma frase: reconstruir, a partir do código, do histórico do git e
de rastros incompletos, as decisões arquiteturais da Horalis e o retrato da
arquitetura de hoje, sem inventar nada.
[...]
Por último, a IA vai ser rápida e convincente. Toda vez que ela afirmar o porquê de
uma decisão, pergunte de onde saiu. Se a resposta for um palpite, você acabou de
achar um Needs Input.
```

Junto com o enunciado, a sessão recebeu estas instruções de condução, que restringem o que o agente pode tocar e como deve provar o que escreve:

```text
Deliver on main of a public fork Hamilton-Dias/mba-ia-desafio-arqueologia-de-decisoes.
Work from a full (non-shallow) clone of the original; history must stay intact
(no rebase/squash/force push), your commits go on top.
Only touch docs/adrs/, docs/HLD.md, docs/c4/, README.md.
Verify every cited hash and path, and run plantuml -checkonly.
```

Prompt de revisão adaptado da dica final do enunciado, usado como checklist para cada motivo antes de aceitá-lo e que vale rodar sobre qualquer ADR gerada por IA:

```text
Para cada frase desta ADR que afirma um motivo, uma alternativa ou uma consequência:
1. cite a fonte exata (hash de commit, caminho de arquivo, ou rastro com data);
2. se a fonte for só o código ou o commit, diga se ele prova o PORQUÊ ou só O QUE mudou;
3. se não houver fonte para o porquê, troque a frase por "Needs Input:" e diga o que
   falta saber;
4. se duas fontes discordarem do motivo, registre as duas, diga qual adotou e por quê.
Não complete lacunas com o que parece razoável.
```

## Erros da IA que foram pegos e corrigidos

1. **Remoção do canal de e-mail tratada como decisão.** No primeiro mapeamento, o commit `5b4aca3` ("remove canal de e-mail dos lembretes", 2023-12-05) entrou como candidato a ADR, com Needs Input sobre o motivo, já que nenhum rastro fala dele. **Evidência que derrubou:** `git show 16d93d2 -- config/lembretes.php` mostra que a cadeia de canais de 2023 já era só `['whatsapp', 'sms']`, e desde `ecca671` (2020) o canal configurado era `sms`. A classe `EmailCanal` já não era usada; apagá-la foi limpeza. **Correção:** saiu da lista de ADRs e foi para os candidatos descartados no índice, com essa justificativa.
2. **Data de decisão sustentada por um commit que não prova a decisão.** A [ADR-011](docs/adrs/ADR-011-migracao-da-vps-para-a-aws.md) (migração para a AWS) foi datada primeiro em 2021-05-11, pelo commit `69b2887`. **Evidência que derrubou:** o diff desse commit só muda `TrustProxies` e o canal de log; ele prepara a aplicação para um balanceador, mas não menciona AWS. O único rastro da decisão é a mensagem do Rafael de 2021-06-07. **Correção:** a data passou a ser 2021-06-07, e a ADR diz explicitamente que a data real da decisão é Needs Input.
3. **Caminhos citados que não existem no repositório.** O rascunho citava entre crases a pasta de anexos dentro de storage/app, o pacote JWT descartado e a imagem do S3 local como se fossem caminhos. **Evidência:** o script de verificação (`git log main --oneline -- <caminho>` vazio e arquivo ausente no HEAD) acusou cada um. Um caminho inventado reprova o critério de evidências. **Correção:** os trechos foram reescritos sem apresentar esses nomes como caminhos.
Dois quase-erros, pegos antes de chegar ao texto final, mas que mostram onde a IA tende a escorregar:

- **Confiar na ata em vez do código.** A ata de 2022-05-20 diz que os jobs carregam o `tenant_id` no payload. O diff de `827b1b7` remove `$tenantId` do construtor de `EnviarLembreteAgendamento`, e no HEAD o job não define tenant no contexto. A ADR-015 registra a divergência como Needs Input, e o HLD a lista como risco.
- **Confiar num rastro antigo para descrever o presente.** O Slack de 2021-08-10 fala em MinIO no ambiente de desenvolvimento; o `docker-compose.yml` do HEAD usa a imagem s3mock da Adobe. O HLD descreve o s3mock e a ADR-012 cita o MinIO só como histórico (`72295a3`).

## Verificações feitas antes de entregar

- Todo hash citado nas ADRs, no índice e no HLD existe (`git cat-file -e`), e todo caminho citado existe no HEAD ou em algum commit da `main`.
- 16 ADRs, numeradas de 001 a 016 sem buracos, na ordem das datas.
- O grafo Mermaid do índice tem exatamente as 12 relações declaradas nos metadados.
- `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` termina com código 0.
- `git merge-base --is-ancestor 683762f main` termina com código 0, e `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista nenhum arquivo.
