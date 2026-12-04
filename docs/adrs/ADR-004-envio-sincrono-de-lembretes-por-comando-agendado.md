# ADR-004: Envio síncrono de lembretes por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:** superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O MVP previa lembrete do atendimento por e-mail para o paciente. A ata do kickoff já indicava "Lembretes: comando agendado no cron (detalhes com a Juliana)". Faltava definir como o envio aconteceria.

## Fatores de decisão

- Volume pequeno: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack, 2019-06-03).
- Infraestrutura mínima: uma VPS com cron, sem fila.

## Opções consideradas

1. Comando `lembretes:enviar`, agendado a cada 10 minutos, que envia os e-mails dentro da própria execução (síncrono, SMTP).
2. Envio assíncrono por fila.

**Needs Input:** a opção 2 só aparece implícita no "por enquanto síncrono mesmo"; as fontes não registram se uma fila foi avaliada a sério em 2019 nem por que foi adiada além do volume.

## Decisão

Opção 1. `php artisan lembretes:enviar` agendado em `app/Console/Kernel.php` a cada 10 minutos (sem `withoutOverlapping`), percorrendo as clínicas, buscando agendamentos das próximas 24 horas sem lembrete, enviando o e-mail na hora e gravando `lembrete_enviado_em`.

## Consequências

### Positivas

- Simples de implementar e operar com três clínicas; rodava em cerca de 20 segundos (Juliana, Slack, 2020-02-11).

### Negativas

- O tempo de execução cresceu com o número de clínicas e com a lentidão do SMTP da VPS. Em 2020-02-10 levou 14 minutos; como o cron chamava a cada 10 minutos, execuções se sobrepuseram e pacientes receberam lembretes duplicados ou triplicados (Slack, 2020-02-11).
- Isso levou à substituição por [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md).

## Evidências

- Commits: `2187466` (lembrete de consulta por e-mail, 2019-06-04), `4115d91` (não mandar lembrete para cancelado), `136dc02` (testes do comando), `d79772d` (o comando é substituído por `lembretes:enfileirar`).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (existiu até `d79772d`), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `docs/ARQUITETURA.md` ("Lembretes"); `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2).
