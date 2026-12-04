# ADR-010: Autenticação da API com Laravel Sanctum e token opaco por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url-dentro-do-monolito.md)) precisava autenticar pacientes. Era preciso conseguir derrubar o acesso: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, Slack, 2021-02-17).

## Fatores de decisão

- Revogação simples de acesso.
- Evitar reinventar sessão.
- Preferir pacote oficial do Laravel a dependência de terceiros.

## Opções consideradas

1. JWT com o pacote jwt-auth, do autor tymon (proposta da Beatriz, que usava no emprego anterior), com blacklist no cache ou token curto com refresh para revogar.
2. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Opção 2: "REST, /api/v1, Sanctum com um token por dispositivo" (Rafael). A opção 1 foi descartada porque o JWT stateless "é chato de revogar" e as saídas propostas seriam "reinventa[r] sessão em cima de jwt"; com Sanctum, "revogar é apagar a linha", e "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Consequências

### Positivas

- Revogação por remoção do registro em `personal_access_tokens`.
- O token identifica o paciente dono; desde `9356b12` (2022-07-12) a clínica da requisição é descoberta pelo dono do token, e o header `X-Clinica` deixou de existir.

### Negativas

- Cada requisição consulta o banco para validar o token.
- Com o schema por clínica ([ADR-003](ADR-003-um-schema-por-clinica-no-banco.md)), a tabela de tokens ficou no schema da clínica e o app precisava mandar o slug no login e no header `X-Clinica` (Slack, 2021-02-18), até a unificação.
- No HEAD, `config/sanctum.php` está com `'expiration' => null`; a coluna `expires_at` existe (`database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`) mas as fontes não mostram uso. **Needs Input:** se tokens sem expiração foram uma escolha consciente.

## Evidências

- Commits: `4381c6b` (instala sanctum, 2021-03-02), `e75f608` (login do paciente por token), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
