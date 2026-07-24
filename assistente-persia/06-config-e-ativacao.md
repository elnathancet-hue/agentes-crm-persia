# Luana (Pérsia) — Config + ativação (conta de produção)

Conta **Atendimento & Vendas** (pipeline `89a1d134…`). Luana = SDR consultiva de diagnóstico:
atende → pré-diagnóstico → qualifica → agenda a call de análise com o time.

## Arquitetura: canvas + emit_event
Este pacote agora está no mesmo padrão do Jordan: a IA conversa e **emite eventos**; o canvas executa as ações determinísticas de tag, funil, agenda e pausa.

- **Roteiro**: conduz a conversa e manda emitir handles (`prediagnostico`, `qualificacao`, `oferecer_call`, `sem_fit`, etc.).
- **Fluxo/canvas**: recebe `emit_event` e executa action nodes (`add_tag`, `move_pipeline_stage`, `offer_appointment_slots`, `cancel_appointment`, `reschedule_appointment`, `stop_agent`).
- **Ferramentas expostas ao LLM**: deixe **somente `emit_event`**. Não habilite `add_tag`, `move_pipeline_stage`, `offer_appointment_slots`, `cancel_appointment`, `reschedule_appointment` ou `stop_agent` como tools do LLM neste modo.
- **Fonte**: posicionamento da Pérsia (Luana lê, não inventa).

## Ações do canvas
| Evento emitido pela IA | Ação no canvas |
|---|---|
| `prediagnostico` | mover para **Prédiagnóstico** |
| `qualificacao` | mover para **Qualificação** |
| `tag_*` | aplicar a tag correspondente |
| `oferecer_call` | enviar menu de horários do serviço `call` |
| `cancelar_call` | cancelar o agendamento ativo do lead |
| `reagendar_call` | liberar o agendamento ativo e reenviar menu de horários |
| `call_agendada` | mover para **Call Agendada** quando o contexto indicar call criada/confirmada |
| `sem_fit` | tag `fit-baixo` → mover **Sem fit** → pausar agente |
| `baixo_orcamento` | tag `baixo-orcamento` → mover **Sem orçamento / achou caro** → pausar agente |
| `nao_prioridade` | tag `objeção-momento` → mover **Não é prioridade agora** → pausar agente |
| `humano_ou_fora_escopo` | pausar agente para humano assumir |

## Config geral
| Item | Valor |
|---|---|
| Status | `draft` até testar |
| Modelo | `gpt-5-mini` |
| Escopo / primário | global · **is_primary: true** |
| Debounce | ~8000-10000 ms |
| Humanização | split ligado (threshold ~300, delay 2s); `auto_pause_minutes` = **30** |

## Passo a passo pra subir
1. **Cadastro / Personalidade / Apresentação:** digitar (ver [01-campos-manuais.md](01-campos-manuais.md)).
2. **Roteiro:** Importar JSON → Substituir → [02-roteiro.json](02-roteiro.json) → Salvar.
3. **Regras Gerais:** Importar JSON → Substituir → [03-regras-gerais.json](03-regras-gerais.json) → Salvar.
4. **Templates:** Importar JSON → [04-templates.json](04-templates.json).
5. **Fonte:** Adicionar fonte → tipo JSON → colar o `data` de [05-fonte-estruturada.json](05-fonte-estruturada.json).
6. **Fluxo:** canvas → Importar fluxo → [fluxo-luana.persia.flow.json](fluxo-luana.persia.flow.json) → preview → Substituir → Salvar canvas.
7. **Tools:** garantir que a IA tenha **somente `emit_event`** no modo canvas. As ações de CRM/agenda/stop são nós do canvas, não toggles do LLM.
8. **Agenda:** vincular um **profissional ao serviço `call`** + definir horários. Sem profissional/disponibilidade, o menu pode vir vazio.
9. **Testar** no WhatsApp real → depois `status: active`.

## Preview esperado do fluxo
O preview não será mais “2 nós e 1 conexão”. Agora ele deve mostrar:

- 1 entrada: conversa iniciada.
- 1 nó de IA.
- 20 caminhos de saída no nó de IA.
- ações de tag, funil, agenda e pausa.
- ferramenta referenciada: `emit_event`.

## Pendências conhecidas
- Serviço `call` ainda precisa ter **profissional + disponibilidade** antes do teste real.
- No modo canvas, não deixe tools nativas de ação ligadas para o LLM, porque isso mistura dois motores e aumenta o risco de chamada errada.
