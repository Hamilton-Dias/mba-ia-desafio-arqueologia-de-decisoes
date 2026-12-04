# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (anúncio), com Juliana Prado, Marcos Teixeira e Beatriz Nogueira; pedido recorrente de Helena Duarte desde 2020
- **Relações:**
  - amends [ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)
  - amends [ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)

## Contexto e problema

Desde 2020 as clínicas pediam WhatsApp, adiado porque o "whatsapp oficial hoje é bem burocrático" ([ADR-008](ADR-008-sms-via-twilio-como-canal-de-lembrete.md)). O SMS era o canal único, configurado no `.env` ([ADR-007](ADR-007-interface-canallembrete-para-canais-de-lembrete.md)). Um piloto em 40 clínicas, em julho e agosto de 2023, comparou os canais.

## Fatores de decisão

- Faltas: no piloto, caíram de 18% (SMS) para 11% (WhatsApp) (Rafael, Slack #geral, 2023-09-12).
- Custo e leitura: o SMS "é caro por mensagem e paciente lê muito menos que whatsapp".
- Consentimento: WhatsApp só para paciente com aceite (`aceita_whatsapp`).
- Não pôr mais um intermediário guardando dado de paciente.

## Opções consideradas

1. Ficar só no SMS ("por que não ficamos só no SMS, já que funcionava?", pergunta do Thiago).
2. WhatsApp por um BSP (provedor intermediário), "o caminho mais comum" segundo o Thiago.
3. WhatsApp direto pela Cloud API da Meta.

## Decisão

Opção 3, como canal principal em todas as clínicas, com SMS de fallback: "o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes". O WhatsApp entrou como mais uma implementação de `CanalLembrete`, e a configuração de canal único foi trocada por uma cadeia (`'canais' => ['whatsapp', 'sms']`) montada por `FabricaDeCanais` e executada por `CanalComFallback`.

- Opção 1: descartada pelos números do piloto e pelo custo do SMS.
- Opção 2: descartada porque os dois BSPs avaliados "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana); "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Consequências

### Positivas

- Queda de faltas no piloto (18% para 11%).
- Pouca mudança no job, graças à interface de 2020.
- O SMS continua cobrindo pacientes sem aceite ou falhas do WhatsApp.

### Negativas

- Dois provedores externos para operar e pagar (Meta e Twilio).
- Mensagens dependem de template aprovado na Meta (`WHATSAPP_TEMPLATE`).
- O aceite do WhatsApp só podia ser marcado no painel; "no app entra na próxima versão" (Beatriz). **Needs Input:** as fontes não confirmam se o aceite chegou ao app; no HEAD não há rota da API para isso.
- Um envio que falha em todos os canais lança `FalhaNoEnvioDoLembrete` e o job é retentado.

## Evidências

- Commits: `174d1ba` (canal de whatsapp pela cloud api, 2023-09-05), `e1dc55f` (opt-in de whatsapp no cadastro do paciente), `16d93d2` (whatsapp como canal principal com fallback para sms, 2023-09-12), `0e38e8f` (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).
