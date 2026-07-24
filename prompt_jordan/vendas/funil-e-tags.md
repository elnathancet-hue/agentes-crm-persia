# Jordan — Funil, Tags e Agendamento (pelo canvas)

Movimento de funil, tags e agendamento são feitos pelo **canvas** (nós de ação disparados por
`emit_event`), **não** pelo roteiro. O **roteiro cuida só da conversa** (qualificar e cotar lendo
a tabela). Assim não há dois motores brigando pelo mesmo trabalho.

## Como os dois se dividem
| Onde | Responsabilidade |
|---|---|
| **Roteiro** (structured prompt) | conduzir a conversa, cotar lendo `Humana Saúde — Tabela de preços` |
| **Canvas** (`fluxo-jordan.persia.flow.json`) | mover no funil, pôr tags, oferecer agenda, encerrar |

O nó de IA tem **gatilhos (handles)**; cada um descreve QUANDO disparar e leva a uma cadeia de
ação que **termina ali** (não volta pro nó de IA — isso evita loop). Depois de cada ação, o sistema
retoma a conversa sozinho na próxima mensagem.

## Handles do nó de IA → o que fazem
| Handle | Dispara quando | Ação |
|---|---|---|
| `contato` | começa a qualificar (idade) | tag **Novo Lead** + mover **Contato** |
| `qualificado` | perfil definido (PF/PJ, obstetrícia) | tag **qualificado** |
| `cotacao_enviada` | apresentou a cotação | tag **Interessado** + mover **Proposta** |
| `negociacao` | dúvida/objeção | tag **Negociando** + mover **Negociacao** |
| `sinal_compra` | sinal de compra / docs | tag **cliente-fechado** + mover **Fechado** |
| `agendar_reuniao` | lead quer reunião | tag **agendou-reuniao** + menu de horários (`reuniao-de-fechamento`) |
| `lead_perdido` | não quer / fora do assunto | mover **Não quer** + `stop_agent` |
| `encerrar` | reativação / pediu humano | `stop_agent` (sem mover) |

## Habilitar (uma vez)
- Card **Ferramentas do agente** (aba Regras): as ações do canvas (mover, tag, agenda, stop) são
  **nós de ação determinísticos** — funcionam sem toggle. O `emit_event` é ligado automático quando
  o nó de IA tem gatilhos.
- **Não** precisa ligar `add_tag`/`move_pipeline_stage` como tool do LLM (o canvas faz isso).

## Nomes reais (já usados nos nós de ação)
**Etapas:** Novo · Contato · Proposta · Negociacao · Fechado · Não quer
**Tags:** Novo Lead · qualificado · Interessado · Negociando · cliente-fechado · agendou-reuniao
**Agenda:** `reuniao-de-fechamento` (Reunião de fechamento) — precisa de um **profissional + horários** atribuídos, senão o menu vem vazio.

## Como subir
1. **Canvas** → botão **Importar fluxo** → [fluxo-jordan.persia.flow.json](fluxo-jordan.persia.flow.json) → preview → **Substituir** → Salvar.
2. **Roteiro** → Importar JSON → Substituir → [roteiro-de-abordagem (1).json](roteiro-de-abordagem%20(1).json) → Salvar.
3. Conferir: fonte `Humana Saúde — Tabela de preços` **ativa**; `cotar_plano` **desligado**; profissional atribuído à `reuniao-de-fechamento`.

## Regra de ouro (pra não voltar o bug)
Nunca faça uma seta de um nó de ação **voltar pro nó de IA** — isso gera loop infinito (o run
falha com `hit_max_iterations`). Cada cadeia de ação deve **terminar** num nó de ação.
