# ADR-007: Interface `CanalLembrete` para desacoplar o job do canal de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (com Helena Duarte, Juliana Prado e Marcos Teixeira na discussão)
- **Relações:** amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Na mesma conversa em que o SMS foi escolhido ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)), Helena pediu: "um dia vai ter WhatsApp, deixa preparado". O job de lembrete chamava o e-mail diretamente (`app/Mail/LembreteConsulta.php`).

## Fatores de decisão

- Trocar ou somar canais sem reescrever o job.
- Expectativa explícita de um canal futuro (WhatsApp).

## Opções consideradas

1. Job chamando o provedor (Twilio) diretamente.
2. Uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, com o e-mail e o SMS como implementações.

## Decisão

Opção 2: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` [...] e o e-mail vira só uma implementação dela. o SMS é outra implementação. quando vier whatsapp é só mais uma" (Rafael, Slack, 2020-03-10). A escolha de canal ficou "por enquanto simples: um canal pra todo mundo, configurado no .env" (variável `LEMBRETES_CANAL`).

**Needs Input:** as fontes não registram por que a escolha do canal por clínica, levantada pela Juliana ("a clínica nas configurações?"), foi deixada para depois, nem se voltou a ser discutida.

## Consequências

### Positivas

- Em 2023 o WhatsApp "entrou como mais uma implementação do `CanalLembrete` [...] quase não mexemos no job"; "a interface de 2020 se pagou" (Slack #geral, 2023-09-12).
- Permitiu um canal de log para desenvolvimento (`8e6ba6a`) e testes dos canais isolados (`4c4d6a8`).

### Negativas

- Um só canal para todas as clínicas até 2023, sem preferência por paciente ou clínica. A regra de um canal único foi alterada pela [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), que passou a usar uma cadeia de canais.

## Evidências

- Commits: `850b301` (interface de canal pros lembretes, 2020-03-10), `ecca671` (config dos lembretes no env), `8e6ba6a` (canal log em dev), `4c4d6a8` (testes dos canais).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/Canais/EmailCanal.php` (existiu até `5b4aca3`), `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
