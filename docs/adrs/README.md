# Decisões arquiteturais da Horalis (2019 a 2025)

Esta pasta reconstrói, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`), as decisões arquiteturais da Horalis. Cada ADR segue o MADR, em português, e cita os commits, arquivos e rastros em que se apoia. O que as fontes não respondem está marcado como **Needs Input**.

Status usados: Proposed, Accepted, Rejected, Deprecated e Superseded. Relações usadas: supersedes / superseded by, amends / amended by, depends on e relates to.

Para o retrato do sistema de hoje, veja o [HLD](../HLD.md) e os diagramas C4 em [`docs/c4/`](../c4/).

## Linha do tempo

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) | Monólito em PHP com Laravel e telas Blade | Accepted | 2019-04-02 | |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 | |
| [ADR-003](ADR-003-um-schema-por-clinica-no-banco.md) | Isolamento com um schema PostgreSQL por clínica | Superseded | 2019-04-02 | depends on 002; superseded by 015 |
| [ADR-004](ADR-004-envio-sincrono-de-lembretes-por-comando-agendado.md) | Envio síncrono de lembretes por comando agendado no cron | Superseded | 2019-06-04 | superseded by 006 |
| [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md) | Anexos no disco local do servidor | Superseded | 2019-06-07 | superseded by 012 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para lembretes | Accepted | 2020-02-12 | supersedes 004 |
| [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md) | Interface `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 | amended by 016 |
| [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md) | SMS via Twilio como canal dos lembretes no lugar do e-mail | Accepted | 2020-03-10 | depends on 007; amended by 016 |
| [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md) | API REST versionada na URL (`/api/v1`) dentro do monólito | Accepted | 2021-02-17 | relates to 001 |
| [ADR-010](ADR-010-sanctum-com-token-opaco-por-dispositivo.md) | Autenticação da API com Sanctum e token opaco por dispositivo | Accepted | 2021-02-17 | depends on 009 |
| [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md) | Migração da VPS única para a AWS | Accepted | 2021-06-07 | |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 | supersedes 005; depends on 011 |
| [ADR-013](ADR-013-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 | depends on 006 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Criptografia de campo para CPF e notas clínicas, com `cpf_hash` | Accepted | 2022-05-04 | |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | supersedes 003; depends on 014 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | WhatsApp pela Cloud API como canal principal, com fallback SMS | Accepted | 2023-09-12 | amends 007 e 008 |

Onde estão os principais **Needs Input**: motivo e alternativas do PostgreSQL (ADR-002), dos anexos em disco local (ADR-005) e da migração para a AWS (ADR-011); revisão do SQS depois da AWS (ADR-006); tokens sem expiração (ADR-010); jobs sem tenant no payload, ao contrário do que a ata previa (ADR-015).

Onde as fontes divergem sobre o motivo: unificação dos schemas, deploy (ata de 2022-05-20) contra economia de RDS (Slack #geral, 2023-10-17). A [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) registra a divergência e por que adotou a ata.

## Relações entre as ADRs

Uma seta por par de ADRs relacionadas, no sentido de quem declara a relação ativa (supersedes, amends, depends on, relates to). As ADRs com status Superseded aparecem em cinza.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade"]
    A002["ADR-002<br/>PostgreSQL"]
    A003["ADR-003<br/>Schema por clínica"]
    A004["ADR-004<br/>Lembretes síncronos no cron"]
    A005["ADR-005<br/>Anexos em disco local"]
    A006["ADR-006<br/>Fila Redis + worker"]
    A007["ADR-007<br/>Interface CanalLembrete"]
    A008["ADR-008<br/>SMS via Twilio"]
    A009["ADR-009<br/>API REST /api/v1"]
    A010["ADR-010<br/>Sanctum"]
    A011["ADR-011<br/>Migração para AWS"]
    A012["ADR-012<br/>Anexos no S3"]
    A013["ADR-013<br/>Sessões no Redis"]
    A014["ADR-014<br/>Criptografia de campos"]
    A015["ADR-015<br/>Schema único com tenant_id"]
    A016["ADR-016<br/>WhatsApp Cloud API + fallback SMS"]

    A003 -->|depends on| A002
    A015 -->|supersedes| A003
    A006 -->|supersedes| A004
    A012 -->|supersedes| A005
    A008 -->|depends on| A007
    A009 -->|relates to| A001
    A010 -->|depends on| A009
    A012 -->|depends on| A011
    A013 -->|depends on| A006
    A015 -->|depends on| A014
    A016 -->|amends| A007
    A016 -->|amends| A008

    classDef superseded fill:#e5e5e5,stroke:#888,color:#555
    class A003,A004,A005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es do curso. Uma decisão vira ADR quando é **estrutural** (muda a forma do sistema: componentes, integrações, dados, implantação), **evidente** (dá para provar nas fontes que ela foi tomada e o que mudou) e **estável** (foi feita para durar, não um teste ou ajuste fino). Faltando um dos três, o candidato fica aqui.

| Candidato | Evidência | Por que não é ADR |
|-----------|-----------|-------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Não é **estável**: foi aberto como teste de duas semanas ("ok, mas é teste. duas semanas e a gente decide") e revertido inteiro. A conclusão do teste foi manter a busca no banco, o que não muda nada na arquitetura vigente. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Não é **estrutural**: ferramenta de formatação de código, sem efeito no sistema em execução. |
| Upgrades de Laravel e PHP (6, 8, 9 e 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Não é **estrutural**: atualização de versão do framework já escolhido na [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md). Rafael registrou que "a api não mudou nada pra fora, [...] só dependência". |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Não é **estrutural** nem **estável**: ajuste fino de parâmetros da fila decidida na [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), refeito sempre que a operação pedir. |
| Hotfix dos lembretes 3 h adiantados (fuso) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Não é **estrutural**: correção de bug (comparação em UTC) introduzido na reescrita da [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). Não há escolha entre alternativas. |
| Remoção da classe `EmailCanal` e do MailHog | `5b4aca3`, `9ca4b39` | Não é **estrutural**: limpeza de código e ambiente. O e-mail tinha deixado de ser o canal configurado em 2020 ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md), `ecca671`) e a cadeia de 2023 (`16d93d2`) só tinha WhatsApp e SMS; a classe já não era usada. |
| Regras de deploy (nada de deploy na sexta, congelamento de fim de ano, migrations grandes só depois das 20h) | `contexto/slack/arquitetura.md` (2020-02-14, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` | Não é **estrutural**: regra de processo do time, não da arquitetura do sistema. |
| Convenção de nomes de branch (prefixos feat e fix) | `contexto/slack/arquitetura.md` (2021-07-14) | Não é **estrutural** nem **evidente**: convenção de trabalho que "ninguém segue muito". |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | Não é **estrutural**: padrão de implementação interno do monólito, sem novo componente ou integração; as fontes não trazem discussão (não é **evidente** como decisão). |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d` | Não é **estrutural**: refatoração interna para painel e API usarem a mesma regra. |
| Entrypoint do compose rodando migrations e seed | `eff7ee9`; `contexto/slack/arquitetura.md` (2025-03-11) | Não é **estrutural**: conveniência do ambiente de desenvolvimento. |

## Material de apoio

O mapeamento de fontes que deu origem às ADRs está resumido no [README da raiz](../../README.md), na seção sobre como a investigação foi conduzida.
