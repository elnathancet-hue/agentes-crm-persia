# Luana — tools no modo canvas (jul/2026)

A Luana agora usa **canvas + `emit_event`**, igual ao Jordan.

## O que habilitar para a IA
Deixe a IA com **somente `emit_event`**.

Não ligue como tools do LLM:

- `add_tag`
- `move_pipeline_stage`
- `offer_appointment_slots`
- `cancel_appointment`
- `reschedule_appointment`
- `stop_agent`

Essas ações existem no fluxo como **action nodes**. A IA só decide qual evento emitir; o canvas faz a ação.

## Agenda
O fluxo usa três caminhos de agenda:

- `oferecer_call` → action node `offer_appointment_slots` com `type_slug: call`.
- `cancelar_call` → action node `cancel_appointment`.
- `reagendar_call` → action node `reschedule_appointment`.

Além disso, o fluxo tem entradas de evento:

- apenas `conversation_started`

O CRM atual aceita uma única entrada por fluxo. Por isso, o movimento para **Call Agendada** fica no handle `call_agendada`, emitido quando a conversa/contexto indicar que a call foi criada ou confirmada.

## Checklist
- [ ] Fluxo importado e salvo.
- [ ] A IA tem apenas `emit_event` disponível.
- [ ] Nenhum toggle de CRM/agenda/stop ficou ligado como tool do LLM.
- [ ] Serviço `call` tem profissional vinculado.
- [ ] Serviço `call` tem disponibilidade configurada.
- [ ] Testar no WhatsApp real, porque menu de agenda não é validado completamente no simulador.
