# ADR-005: Anexos guardados no disco local do servidor

- **Status:** Superseded
- **Data:** 2019-06-07
- **Decisores:** Juliana Prado (autora do commit). **Needs Input:** quem mais participou.
- **Relações:** superseded by [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A recepção precisava enviar exames e documentos ligados a um agendamento. Era preciso decidir onde guardar os arquivos.

## Fatores de decisão

**Needs Input:** as fontes não registram o porquê. Não há ata, mensagem de Slack nem e-mail sobre a escolha; só o commit e a descrição em `docs/ARQUITETURA.md`. Plausível, mas não comprovado: produção numa única VPS (ata do kickoff) tornava o disco local suficiente.

## Opções consideradas

**Needs Input:** as fontes não citam alternativas (armazenamento de objetos, banco) avaliadas em 2019.

## Decisão

Arquivos numa subpasta `anexos` dentro de `storage/app` (disco `anexos`, driver `local`, em `config/filesystems.php`), separados por agendamento. O download passava pelo Laravel (`GET /anexos/{id}`), que conferia o login antes de entregar o arquivo.

## Consequências

### Positivas

- Download sempre autenticado pela aplicação (`docs/ARQUITETURA.md`).

### Negativas

- O arquivo ficava preso à máquina. Quando a segunda instância da aplicação entrou atrás do balanceador em 2021-08-09, uploads feitos numa instância davam 404 na outra ("o anexo sumiu", Slack, 2021-08-10). Isso levou à substituição por [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md).

## Evidências

- Commits: `33e9bfb` (upload de anexos no agendamento, 2019-06-07), `1eec607` (substituição por S3).
- Arquivos: `config/filesystems.php`, `app/Http/Controllers/AnexoController.php`, `database/migrations/2019_06_07_110000_create_anexos_table.php`.
- Rastros: `docs/ARQUITETURA.md` ("Anexos"); `contexto/slack/arquitetura.md` (2021-08-10).
