# ADR-008: SMS via Twilio como canal dos lembretes no lugar do e-mail

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte (com Juliana Prado e Marcos Teixeira)
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Seis clínicas relataram a mesma coisa: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro de 2020 (Helena, Slack, 2020-03-10). Os lembretes saíam só por e-mail.

## Fatores de decisão

- Reduzir faltas: o problema era o paciente não abrir o e-mail, "não é questão de horário".
- Rapidez de entrega: "sms dá pra fazer rápido".
- Não construir infraestrutura própria de mensageria: "provedor externo, não vou inventar nada".

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário (por exemplo, 24 h e 2 h antes), proposta do Marcos.
2. WhatsApp.
3. SMS por um provedor externo (Twilio).

## Decisão

Opção 3: SMS pelo Twilio ("API simples e tem número brasileiro"), implementado como mais um `CanalLembrete` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)) e configurado como canal único via `.env` (`LEMBRETES_CANAL=sms`). Entrou primeiro nas três parceiras em 2020-03-16.

- Opção 1: descartada porque "o paciente não abre o e-mail" (Helena) e "ficar só no e-mail não resolve as faltas" (Rafael).
- Opção 2: adiada porque "whatsapp oficial hoje é bem burocrático" (Juliana).
- **Needs Input:** as fontes não dizem se outros provedores de SMS foram comparados; só o Twilio é citado.

## Consequências

### Positivas

- O lembrete passou a chegar por um canal que o paciente lê mais que o e-mail.
- O SMS continua no HEAD como fallback do WhatsApp ([ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

### Negativas

- Custo por mensagem ("uns centavos", Slack, 2020-03-11). Em 2023, Rafael registrou que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" e que as faltas no piloto com SMS estavam em 18%.
- Dependência de um provedor externo: instabilidade do Twilio em 2024-03-11 deixou jobs presos e repetidos (Slack, 2024-03-12).
- Exigiu normalizar telefone (`13eb367`, `app/Lembretes/Telefone.php`).
- O e-mail deixou de ser o canal configurado; a classe `EmailCanal` permaneceu no código até `5b4aca3` (2023-12-05).

## Evidências

- Commits: `8aad430` (canal de sms twilio, 2020-03-12), `ecca671` (config dos lembretes no env), `13eb367` (telefone sem DDD no SMS).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16; 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
