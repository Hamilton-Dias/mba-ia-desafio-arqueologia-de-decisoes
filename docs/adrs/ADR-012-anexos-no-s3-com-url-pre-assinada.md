# ADR-012: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (com Thiago Fonseca e Juliana Prado)
- **Relações:**
  - supersedes [ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md)
  - depends on [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Com a segunda instância da aplicação atrás do balanceador, exames enviados pela recepção davam 404 "uma vez sim uma vez não": o upload caía numa instância e o download na outra, porque os anexos ficavam no disco local ([ADR-005](ADR-005-anexos-no-disco-local-do-servidor.md)). A segunda instância foi retirada até resolver (Slack, 2021-08-10).

## Fatores de decisão

- Arquivos acessíveis por qualquer instância.
- Anexos são dados de saúde: "o arquivo nunca fica público".
- Infraestrutura já na AWS ([ADR-011](ADR-011-migracao-da-vps-para-a-aws.md)).

## Opções consideradas

1. Manter uma instância só (paliativo adotado em 2021-08-10).
2. Mover os anexos para o S3, com download por URL pré-assinada de curta duração.

**Needs Input:** as fontes não registram outras alternativas avaliadas (volume compartilhado entre instâncias, por exemplo) nem por que o download deixou de passar pelo Laravel em favor da URL pré-assinada.

## Decisão

Opção 2: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos" (Rafael). Bucket com bloqueio de acesso público e criptografia, role da aplicação só com put/get. Os cerca de 41 mil arquivos foram copiados pelo comando `anexos:migrar-para-s3` e os locais apagados em 2021-08-19. No HEAD, `ArmazenamentoAnexos` grava em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}` e gera URL válida por 10 minutos.

## Consequências

### Positivas

- Duas instâncias de volta no balanceador; upload e download funcionando alternando instância (Slack, 2021-08-18).
- O acesso ao arquivo continua exigindo login no painel para obter a URL, que expira.

### Negativas

- Dependência de um serviço externo também no desenvolvimento (MinIO no compose em `72295a3`; no HEAD, a imagem s3mock da Adobe).
- Quem obtém a URL pode compartilhá-la enquanto ela vale (10 minutos).
- Exigiu correção de `Content-Type` dos anexos (`6ac7756`).

## Evidências

- Commits: `72295a3` (disco s3 e serviço s3 local no compose, 2021-08-10), `1eec607` (anexos no s3 com url temporária), `220dd2e` (comando para migrar anexos locais), `6ac7756` (content-type).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (existiu até `d7a7363`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
