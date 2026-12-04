# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com `cpf_hash` para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima e Helena Duarte, por orientação de Paula Mendes (DPO); implementação de Rafael Lima e Juliana Prado
- **Relações:** nenhuma declarada aqui (a [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) depends on esta)

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe avaliava deixar de separar cada clínica no seu schema e guardar os dados de todas juntas. A DPO foi consultada e respondeu por escrito em 2022-05-03: unificar não é proibido, mas "muda o nível de proteção que hoje vem 'de graça' pela separação".

## Fatores de decisão

- Dado de saúde (notas clínicas) e CPF são sensíveis.
- A criptografia de disco do banco gerenciado "não basta": não protege contra acesso pela aplicação nem contra uma consulta que traga registros de outra clínica.
- A recepção busca paciente por CPF "o tempo todo".

## Opções consideradas

1. Confiar só na criptografia em repouso do banco gerenciado (descartada pela DPO).
2. Criptografar `cpf` e `notas_clinicas` campo a campo na aplicação, com um hash com chave do CPF para a busca.

## Decisão

Opção 2, aceita por Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". No código: cast `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`, coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`), e comando para converter os dados existentes.

## Consequências

### Positivas

- Quem olha a tabela vê texto cifrado; só a aplicação, com a chave, lê.
- A busca por CPF continua funcionando por comparação do `cpf_hash`.
- Cumpre a condição para a unificação de schemas ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

### Negativas

- Não é possível buscar por trecho de CPF nem ordenar por ele; a busca é só por CPF completo.
- Duas chaves para guardar fora do banco (`APP_KEY` para o cast e `CPF_HASH_KEY` para o hash); perder ou trocar a chave exige reprocessar os dados.

## Evidências

- Commits: `1be1d22` (criptografia de cpf e notas clínicas, 2022-05-10), `98ff77d` (busca por cpf com hash), `1896d92` (comando para criptografar dados existentes), `0b019de` (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação de 2022-05-03 e resposta de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` ("Condição para a migração").
