# ADR-009: API REST versionada na URL (`/api/v1`), dentro do monólito, para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira (com Marcos Teixeira e Juliana Prado)
- **Relações:** relates to [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)

## Contexto e problema

O app do paciente (ver horários livres, marcar, listar e cancelar agendamentos) precisava de uma API. Até então tudo era Blade ([ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)). App de loja não permite forçar atualização: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz, Slack, 2021-02-17).

## Fatores de decisão

- Não quebrar o contrato com versões antigas do app.
- Facilidade de enxergar a versão no log e de rotear.
- Simplicidade: "a api mora no mesmo monolito, em routes/api.php" (Rafael).

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`); mudança grande vira `/api/v2` e a v1 continua viva.
2. REST com a versão no header (sugestão do Marcos: "não seria mais 'correto'?").
3. GraphQL, previsto nos "Próximos passos" do `docs/ARQUITETURA.md` de 2019. **Needs Input:** essa opção não aparece na discussão de 2021; as fontes não dizem quando nem por que foi abandonada.

## Decisão

Opção 1, no mesmo monólito: "vai de URL. simples" (Rafael). A opção 2 foi descartada porque "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz).

## Consequências

### Positivas

- O app 3.0 continuou na `/api/v1` sem precisar de v2 (Slack, 2023-08-01); o upgrade para Laravel 10 não mudou nada para fora (2023-07-05).
- Painel e API compartilham models, regras de agenda e o serviço de disponibilidade (`8cd4f7d`).

### Negativas

- Compromisso de manter a v1 enquanto houver app antigo instalado.
- API e painel compartilham o mesmo deploy: o incidente de 2022-04-12 derrubou também `GET /api/v1/agendamentos` (postmortem).
- O contrato ficava num workspace do Postman, cujo link quebrou depois (Slack, 2021-02-22 e 2022-01-19); o repositório não tem especificação da API.

## Evidências

- Commits: `4381c6b` (instala sanctum e `routes/api.php`), `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` ("Próximos passos").
