# Jordan — Funil, Tags e Agendamento

Movimento de funil, tags e agendamento entregues pelo Jordan **via tool, durante a conversa**
(a IA chama a ferramenta e continua falando). Assim ele nunca sai da conversa no meio e continua
lendo a fonte de preços para cotar.

> **Por que não é por `emit_event`/nós de ação no meio:** o `emit_event` tira a IA da conversa e
> encerra o turno antes de cotar. Só os **encerramentos** (lead perdido / handoff) ficam como nós
> de ação determinísticos no fim do fluxo.

## Arquitetura
- **Fluxo** ([fluxo-jordan.persia.flow.json](fluxo-jordan.persia.flow.json)): `entry → nó de IA` +
  duas saídas terminais — `lead_perdido` → mover **Não quer** → `stop_agent`; `encerrar` → `stop_agent`.
- **Roteiro** ([roteiro-de-abordagem (1).json](roteiro-de-abordagem%20(1).json)): manda a IA chamar
  `add_tag` / `move_pipeline_stage` / `offer_appointment_slots` nas fases certas.

## Como habilitar (card "Ferramentas do agente", aba Regras — toggles 1-clique)
- **Etiquetar lead** (`add_tag`)
- **Mover no funil** (`move_pipeline_stage`)
- **Agendar reunião** (`offer_appointment_slots`)

Depois **Salvar**. `stop_agent` é feito pelos nós de ação do fluxo (não precisa como tool).

## Nomes reais usados (precisam existir no CRM, exatamente assim)
**Funil (etapas):** Novo · Contato · Proposta · Negociacao · Fechado · Não quer
**Tags:** Novo Lead · qualificado · Interessado · Negociando · cliente-fechado · agendou-reuniao
**Serviço de agenda:** `reuniao-de-fechamento` (Reunião de fechamento)

## Mapa (fase do roteiro → o que a IA chama)
| Fase | Tag | Move | Agenda |
|---|---|---|---|
| 2 · Idade (início) | `Novo Lead` | `Contato` | — |
| 4 · Perfil PF/PJ definido | `qualificado` | — | — |
| 6/7 · Cotação apresentada | `Interessado` | `Proposta` | — |
| 8 · Dúvidas/negociação | `Negociando` | `Negociacao` | — |
| 9 · Agendar reunião | `agendou-reuniao` | — | `offer_appointment_slots` (reuniao-de-fechamento) |
| 10 · Sinal de compra/docs | `cliente-fechado` | `Fechado` | — |
| 11 · Reativação | — | — | encerra (handle `encerrar` → stop) |
| 12 · Fora do escopo | — | `Não quer` (se perdido) | encerra (handle `lead_perdido`/`encerrar`) |

## Preço
Continua via **fonte estruturada** (`precos.json` / `promocoes-junho-2026.json`). O Jordan lê a
tabela — não usa a tool `cotar_plano` (n8n). Se o `cotar_plano` estiver habilitado no agente,
**desligue**, para não competir com a leitura da fonte.

## Como subir
1. Ligar os 3 toggles acima + Salvar.
2. Reimportar [roteiro-de-abordagem (1).json](roteiro-de-abordagem%20(1).json) (Importar JSON → Substituir) + Salvar.
3. No canvas → **Importar fluxo** → [fluxo-jordan.persia.flow.json](fluxo-jordan.persia.flow.json) → preview → Substituir.
4. Conferir que a fonte de preços está ativa e o `cotar_plano` está desligado.
