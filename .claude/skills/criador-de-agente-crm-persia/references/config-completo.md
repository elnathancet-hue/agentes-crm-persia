# Config Completo — Agente de IA do CRM Persia

Referencia tecnica dos campos, defaults, limites e tabelas. Contrato de tipos em
`packages/shared/src/ai-agent/` (READ-ONLY apos merge — muda via migration). Server actions
em `apps/crm/src/actions/ai-agent/`. Runtime em `apps/crm/src/lib/ai-agent/`.

> Os numeros abaixo refletem o estado do sistema em jun/2026. Confirme no codigo
> (`packages/shared/src/ai-agent/types.ts` + migrations) antes de afirmar valores criticos.

---

## 1. Campos principais — tabela `agent_configs`

| Campo | Tipo | Default / Range | Significado |
|---|---|---|---|
| `id` | UUID | auto | PK |
| `organization_id` | UUID | — | Dono |
| `name` | TEXT | obrigatorio | Nome (recomendado <100 chars) |
| `description` | TEXT | null | Opcional |
| `status` | enum | `draft` | `draft` \| `active` \| `paused` |
| `scope_type` | enum | `global` | `global` \| `department` \| `pipeline` |
| `scope_id` | UUID | null | Aponta departamento/pipeline quando escopo restrito |
| `model` | TEXT | `gpt-5-mini` | `gpt-5` \| `gpt-5-mini` \| `gpt-4o` \| `gpt-4o-mini` |
| `system_prompt` | TEXT | `''` | Prompt cru (ou null se usar structured) |
| `structured_prompt_config` | JSONB | null | Editor SDR (recomendado) — ver secao 3 |
| `behavior_mode` | enum | `flow` | so `flow` aceito (canvas) |
| `is_primary` | bool | false | No max 1 TRUE por org (roteador de entrada) |
| `new_lead_stage_id` | UUID | null | Stage CRM pra novos leads |
| `on_appointment_created_stage_id` | UUID | null | Stage ao IA criar agendamento |
| `guardrails` | JSONB | ver sec.9 | Limites de execucao |
| `debounce_window_ms` | int | 10000 | 0–60000 |
| `humanization_config` | JSONB | ver sec.6 | Comportamento humano |
| `validation` | JSONB | ver sec.7 | Validacao de resposta |
| `structured_sources` | JSONB[] | [] | Fontes de dados (json/mcp) |
| `message_templates` | JSONB[] | [] | Templates de mensagem |
| `pause_segment_ids` | string[] | [] | Silencia agente nesses segmentos |
| `calendar_connection_id` | UUID | null | Conexao Google Calendar p/ agendamento |

Arquivos: `packages/shared/src/ai-agent/types.ts:270-349`, `apps/crm/supabase/migrations/017_ai_agent_core.sql`.

---

## 2. Modelos (provider = OpenAI exclusivo)

| Modelo | Input $/1M | Output $/1M | Uso |
|---|---|---|---|
| `gpt-5` | 1.25 | 10 | Raciocinio pesado |
| `gpt-5-mini` | 0.25 | 2 | **Default** — melhor custo/qualidade |
| `gpt-4o` | 2.5 | 10 | Legado |
| `gpt-4o-mini` | 0.15 | 0.6 | Fluxos simples/baratos; tambem usado interno (sumarizacao) |

Custo por run: `calculateCostUsdCents(model, tokensIn, tokensOut)` em `cost.ts`.

> ⚠️ **gpt-5 / gpt-5-mini sao modelos de reasoning** — gastam `reasoning_tokens` (cobrados como
> output) que nao aparecem na resposta. O custo real por run pode ser bem acima do texto visivel;
> ja houve bug de contabilizacao desses tokens. Pra fluxos simples, `gpt-5-mini` ou `gpt-4o-mini`
> evitam o overhead de reasoning. Confirme precos/modelos em `cost.ts` antes de cotar custo.

---

## 3. Structured Prompt (editor SDR) — `structured_prompt_config`

**Fonte da verdade (#504, jun/2026):** `structured_prompt_config` é a **fonte
editável**; `system_prompt` é **PROJEÇÃO gerada no SERVIDOR** no save (`configs.ts`
via `resolveSavedSystemPrompt` → `compileStructuredPrompt`). Se o structured tem
conteúdo autorado, a projeção do servidor **vence** o `system_prompt` mandado pelo
client (mata o drift). Structured vazio/ausente → mantém o `system_prompt` raw
(template). **Runtime lê `system_prompt`** (não o raw). Dois avisos:
- **Prompt por nó** (`node.data.system_prompt`, no canvas) é **eixo separado** —
  concatenado com o global no runtime; não passa por esta compilação.
- **Salve antes de testar:** Tester e runtime usam o `system_prompt` SALVO; edição
  não-salva não é testada.

Compilado via `compileStructuredPrompt()`
(`packages/shared/src/ai-agent/structured-prompt.ts`). Componentes:

1. **Identity** (6 campos, interpolados nas regras): `agent_name`, `company`, `segment`,
   `channel`, `region`, `goal`.
2. **Personality:**
   - `tone.preset`: `direct_commercial` | `consultive_empathic` | `formal_institutional` | `casual_youth`
   - `tone.custom_instruction`: override
   - `personality_traits[]`: bullets opcionais
3. **Master prompt:** texto livre (interpola identidade).
4. **Commercial rules:** array de fases — `{ title, profile_label, description[] }`.
5. **Prohibited actions:** lista do que o agente nunca faz.

Ordem do prompt compilado: `# Data Atual` → Identidade → Personalidade → Objetivo →
Fluxo comercial (master + regras) → Acoes proibidas.

**Injetados em runtime** (alem do prompt): bloco de knowledge (RAG), structured sources,
templates, lista de tools disponiveis, contexto do lead (nome/telefone/email), catalogos
(usuarios/agentes/tags).

### 3.1 Como o editor SDR realmente recebe os dados (NAO e um JSON unico)

O editor (`packages/ai-agent-ui/src/components/StructuredPromptEditor.tsx` + `RulesTab.tsx`)
divide o structured prompt em blocos com formas de entrada DIFERENTES. Nao existe "importar o
agente inteiro num JSO so" — cada bloco e separado:

| Bloco no editor | Campo | Como entra | Shape do JSON (quando ha import) |
|---|---|---|---|
| Cadastro de Informacoes | `identity` (6 campos) | **digitar** (form) | — sem JSON |
| Personalidade | `personality_traits` + `tone` | **digitar** (chips + preset + instrucao) | — sem JSON |
| Apresentacao do Agente | `master_prompt` | **digitar** (textarea) | — sem JSON |
| Roteiro de Abordagem | `commercial_rules` | botao **Importar JSON** (replace/merge) | `array` de `{title*, profile_label, description}` — `description` e **string** (bullets em `\n`); `id` opcional (auto nanoid) |
| Regras Gerais | `prohibited_actions` | botao **Importar JSON** | `array` de **strings** `["regra 1","regra 2"]` |
| Templates de mensagem | `message_templates` | botao **Importar JSON** | `array` de `{key*, name*, message*, usage, mode}` — `key` so `[a-z0-9_]`; `mode` opcional (default `ai_suggestion`); **`no_split` e IGNORADO no import** (so toggle na UI, e so vale em `ai_suggestion`) |
| Fontes estruturadas | `structured_sources` | modal "Adicionar fonte" (cola o `data`) | objeto JSON inline, **uma fonte por vez** (sem import em lote) |

Validadores: `parseRulesJson` (roteiro, exige `title`), `parseGeneralRulesJson` (array de
strings nao-vazias, dedup), `parseTemplateJson` (exige `key`/`name`/`message`). Roteiro e Regras
tem modo **Substituir** vs **Mesclar**. Ao montar o material para o usuario, entregue **arquivos
separados** por bloco (um para roteiro, um para regras, um para templates) + os campos manuais
em texto — nao um mega-JSON, que nao importa.

### 3.2 Fase padrao OBRIGATORIA: "Fora do escopo" → `stop_agent`

**Todo agente deve ter, como ultima fase do roteiro, uma fase "Fora do escopo"** que chama
`stop_agent` (pausa a IA e passa pra um atendente humano). Serve de rede de seguranca quando o
lead foge do assunto comercial ou pede explicitamente uma pessoa.

Modelo (adapte `profile_label`/empresa ao caso):
- **title:** `Fase N · Fora do escopo`
- **profile_label** (frase modelo): `Certo, ja ja damos continuidade por aqui.`
- **description (bullets):**
  - Quando usar: o lead pede algo fora do atendimento comercial (assunto nao relacionado ao
    produto, suporte tecnico aprofundado, encaminhamento a terceiros) ou pede para falar com
    uma pessoa/atendente.
  - Responda curto e humano, exatamente: `Certo, ja ja damos continuidade por aqui.`
  - Se for pedido de audio: `No momento nao consigo enviar audio por aqui. Certo, ja ja damos continuidade por aqui.`
  - Em seguida chame `stop_agent`.
  - Nao explique demais nem prometa prazo de retorno. Use so quando for realmente fora do
    escopo — duvida comum sobre o produto continua no fluxo normal.

Requer a tool `stop_agent` **habilitada** (`is_enabled=true` — o runtime auto-inclui).
(Jul/2026: `allow_human_handoff` NÃO é mais pré-requisito — a coluna guardrails é ignorada
pelo runtime e `stop_agent` funciona sempre; ver §9.)

### 3.3 Exemplos KNOWN-GOOD (copie a forma, adapte o conteudo)

> Estes shapes batem com os validadores reais (`parseRulesJson`, `parseGeneralRulesJson`,
> `parseTemplateJson`). Se o seu JSON nao parece com isto, **vai falhar a importacao.**

**Roteiro de Abordagem** — array; cada fase: `title` (obrigatorio), `profile_label` (uma FRASE
MODELO que o agente usaria, em 1a pessoa, NAO um rotulo descritivo), `description` (**STRING**;
bullets separados por `\n`, nao array). `id` opcional. `{{company}}` etc. sao interpolados.
```json
[
  {
    "title": "Fase 1 · Abertura",
    "profile_label": "Oi! Aqui e a Ana, do time da {{company}}. Como posso te ajudar hoje?",
    "description": "Cumprimente pelo nome e se apresente\nFaca apenas uma pergunta de abertura\nEscute antes de oferecer"
  },
  {
    "title": "Fase 2 · Fora do escopo",
    "profile_label": "Certo, ja ja damos continuidade por aqui.",
    "description": "Quando o lead foge do assunto ou pede um humano, responda curto e chame `stop_agent`\nNao prometa prazo de retorno"
  }
]
```

**Regras Gerais** (`prohibited_actions`) — array de **STRINGS** simples (nao objetos):
```json
[
  "Nunca prometer desconto, condicao especial ou prazo que nao foi confirmado.",
  "Nunca usar travessao (— ou –); use virgula, dois-pontos ou reticencias.",
  "Sempre dar um proximo passo concreto: agendar ou transferir."
]
```

**Templates** (`message_templates`) — array; `key` (obrigatorio, so `[a-z0-9_]`, sem espaco),
`name` (obrigatorio), `message` (obrigatorio). `usage` e `mode` (`ai_suggestion`|`fixed_response`,
default `ai_suggestion`) opcionais. **`no_split` e ignorado na importacao** (so toggle na UI):
```json
[
  {
    "key": "saudacao",
    "name": "Saudacao inicial",
    "usage": "Primeira resposta ao lead novo.",
    "mode": "ai_suggestion",
    "message": "Oi {{lead.name}}! Que bom falar com voce. Me conta: como posso ajudar?"
  }
]
```
Variaveis suportadas no `message`: `{{lead.name}}`, `{{lead.phone}}`, `{{lead.email}}`.

### 3.4 EXEMPLO COMPLETO end-to-end (copie a forma de entrega)

> Um agente inteiro montado, no formato em que ele REALMENTE e entregue: campos manuais em
> texto + 1 arquivo JSON por bloco importavel + tools + fonte + knobs. Este e o "molde da
> maquina montada" — adapte o conteudo ao negocio, mantenha a estrutura.

**Descoberta (resumo):** Clinica OdontoSorriso, avaliacao gratuita. 2 dentistas
(Dra. Marina, Dr. Paulo) cadastrados em `user_services` p/ o servico "avaliacao". Objetivo do
agente: qualificar a necessidade e **agendar a avaliacao**. Canal WhatsApp, agente unico primario.

**(a) Campos MANUAIS (digitar no editor — Cadastro / Personalidade / Apresentacao):**
- Cadastro (`identity`): agent_name=`Lia`, company=`OdontoSorriso`, segment=`Odontologia`,
  channel=`WhatsApp`, region=`Sao Paulo`, goal=`agendar uma avaliacao gratuita`.
- Personalidade: `tone.preset = consultive_empathic`; traits: `acolhedora`, `objetiva`,
  `sem jargao tecnico`.
- Apresentacao (`master_prompt`): "Voce e a Lia, recepcao da {{company}}. Acolhe quem chega com
  duvida sobre tratamento, entende a necessidade em 1–2 perguntas e conduz pra uma avaliacao
  gratuita. Fala simples, como uma recepcionista experiente — nunca da diagnostico nem preco
  fechado de tratamento."

**(b) Roteiro de Abordagem** — arquivo JSON (Importar → Substituir):
```json
[
  {
    "title": "Fase 1 · Abertura",
    "profile_label": "Oi! Aqui e a Lia, da {{company}}. Como posso te ajudar hoje?",
    "description": "Cumprimente pelo nome quando houver\nFaca UMA pergunta de abertura sobre o que a pessoa precisa\nNao liste servicos nem precos de cara"
  },
  {
    "title": "Fase 2 · Entender a necessidade",
    "profile_label": "Entendi! Faz tempo que sente isso? Ja passou com dentista por causa disso?",
    "description": "Identifique a queixa principal (dor, estetica, rotina)\nNo maximo 2 perguntas curtas\nValide com empatia antes de oferecer a avaliacao"
  },
  {
    "title": "Fase 3 · Oferecer a avaliacao",
    "profile_label": "O melhor caminho e uma avaliacao gratuita pra um dentista te examinar e montar um plano. Posso ver os horarios?",
    "description": "Explique que a avaliacao e gratuita e sem compromisso\nQuando a pessoa topar, chame `offer_appointment_slots` com type_slug `avaliacao`\nNAO escreva horarios em texto — o menu mostra os horarios e o profissional"
  },
  {
    "title": "Fase 4 · Fora do escopo",
    "profile_label": "Certo, ja ja damos continuidade por aqui.",
    "description": "Quando o lead foge do assunto ou pede um humano, responda curto e chame `stop_agent`\nNao prometa prazo de retorno\nNunca de diagnostico ou preco de tratamento por aqui"
  }
]
```

**(c) Regras Gerais** (`prohibited_actions`) — arquivo JSON:
```json
[
  "Nunca dar diagnostico odontologico nem afirmar qual tratamento a pessoa precisa.",
  "Nunca prometer preco, desconto ou prazo de tratamento — isso e definido na avaliacao.",
  "Sempre conduzir pra um proximo passo concreto: agendar a avaliacao ou transferir.",
  "Nunca usar travessao (— ou –); use virgula ou dois-pontos."
]
```

**(d) Templates** — arquivo JSON:
```json
[
  {
    "key": "saudacao",
    "name": "Saudacao inicial",
    "usage": "Primeira resposta ao lead novo.",
    "mode": "ai_suggestion",
    "message": "Oi {{lead.name}}! Aqui e a Lia, da OdontoSorriso. Me conta: o que voce esta sentindo ou querendo resolver?"
  }
]
```

**(e) Fonte estruturada** (`structured_sources`, tipo `json`, `data_type: services`) — modal, 1 por vez:
```json
{ "servicos": [
  { "nome": "Avaliacao", "slug": "avaliacao", "duracao_min": 30, "valor": "gratuita" },
  { "nome": "Limpeza", "slug": "limpeza", "valor": "a definir na avaliacao" }
] }
```

**(f) Tools** (so as necessarias, no `enabled_tools` do flow): `offer_appointment_slots`,
`add_tag` (ex: tag `avaliacao-oferecida`), `transfer_to_user`, `stop_agent`.

**(g) Knobs:** `model = gpt-5-mini`; `debounce_window_ms = 10000`;
`humanization.split_enabled = true` (threshold ~200, delay 2s); `validation.blocked_promises`
inclui "desconto", "gratis o tratamento", "preco"; `guardrails.allow_human_handoff = true`;
`on_appointment_created_stage_id` = etapa "Avaliacao agendada"; **`status = draft`** ate testar
no Simulador.

> Note como o agendamento aqui NAO usa Google Calendar: as tools de agenda nativa leem
> `agenda_services` (slug `avaliacao`) + `availability_rules` dos 2 dentistas. Como ha 2
> profissionais em `user_services`, `offer_appointment_slots` manda primeiro o menu de
> profissional e depois os horarios — sem nenhuma config extra.

---

## 4. Tools — tabela `agent_tools`

Um-para-muitos com `agent_configs`. Campos: `name` (unico por agente, snake_case),
`description` (visivel ao LLM), `input_schema` (JSON Schema strict: todos em `required[]`,
`additionalProperties:false`), `execution_mode` (`native` | `n8n_webhook` | `mcp`),
`native_handler`, `webhook_url`/`webhook_secret`, `mcp_server_id`, `is_enabled`.

> ⚠️ **Fonte da verdade das tools (#502) — NÃO oriente por `enabled_tools`:**
> - **Ações determinísticas** (disparadas por edge, sem LLM) → **action nodes do canvas**.
> - **Tools chamadas pelo LLM** (webhook custom + nativas) → **`agent_tools.is_enabled`**.
>   O runtime **auto-inclui** toda tool `native`/`n8n_webhook` com `is_enabled=true` da config
>   (`loadEnabledTools`), independente do canvas. **É a fonte principal.**
> - **`flowConfig.enabled_tools`** → **legacy/secundário**, NÃO é UI ativa (só round-trip do
>   FlowCanvas + seed de template). Para native/webhook é redundante com o `is_enabled`.
> - **Exceção MCP:** o auto-include NÃO cobre `execution_mode='mcp'` → **tools MCP só chegam ao LLM
>   via `enabled_tools`**. Por isso ele **não pode ser removido** ainda. Detalhes em
>   `docs/AI_AGENT_CONFIG_AUDIT.md §5.1`.

### Presets nativos por categoria (catalogo real em `tool-presets.ts`)
- **Handoff:** `stop_agent`, `close_conversation`
- **Transferencia:** `transfer_to_user`, `transfer_to_agent`
- **Tags:** `add_tag`, `remove_tag`
- **Atribuicao:** `assign_product`, `assign_department`, `assign_source`
- **Distribuicao:** `round_robin_user`, `round_robin_agent`
- **Notificacao:** `trigger_notification`
- **Midia:** `send_media`, `send_audio`
- **Agendamento:** `create_appointment`, `list_lead_appointments`, `cancel_appointment`,
  `reschedule_appointment`, `get_available_slots`, `confirm_appointment`,
  `offer_appointment_slots`
  - **`offer_appointment_slots`** (jun/2026, PR #494): envia os horarios livres como
    **menu interativo** (lista WhatsApp via `provider.sendMenu`). Cada item carrega um id
    codificado `agbk:<epochMin>:<duration>:<slug>:<userId>`; quando o lead **toca**, o
    `incoming-pipeline` faz o booking DETERMINISTICO (`lib/agenda/slot-menu-booking.ts` →
    reaproveita `createAppointmentHandler`, revalida disponibilidade+conflito) — sem a IA
    reconfirmar. **O tap E o agendamento** (mata o Bug #7 de alucinacao de confirmacao).
    Input: `type_slug` (recomendado), `start_date?`, `days_ahead?` (1-14), `duration_minutes?`,
    `intro_text?`. **Multi-profissional:** servico com >1 profissional elegivel
    (`user_services` N:N ∩ `availability_rules` default) → menu de PROFISSIONAL primeiro
    (id `agpro:<slug>:<userId>`), depois horarios do escolhido; o profissional escolhido e
    forcado via `create_appointment.user_id` (override INTERNO, nao exposto ao LLM).
    **Fallback texto** p/ Meta Cloud/Instagram. Guardrail de prompt injetado pelo runtime
    (`flow/runner.ts`): "sempre ofertar via menu, nunca escrever horarios em texto".
    Aditivo, **sem migration**, opt-in. Pre-req: `agenda_services` + `availability_rules`
    (+ `user_services` p/ multi-prof).
- **Funil:** `move_pipeline_stage`
- **Controle de fluxo:** `emit_event` (ramifica pra saidas nomeadas de no)
- **Lead:** `set_lead_custom_field`

Presets sao "gateados" por `shipped_in_pr` (UI desabilita o que ainda nao subiu).
Criar tool: `createToolFromPreset(handler)` / `createCustomTool` / `createMcpTool`
(`apps/crm/src/actions/ai-agent/tools.ts`). Catalogo em `tool-presets.ts`.

**Webhook (n8n):** HMAC-SHA256, secret min 32 chars, allowlist de hostname (anti-SSRF).

---

## 5. Knowledge / RAG e structured sources

### structured_sources (`types.ts:20-74`)
- Tipo `json`: dados inline + `data_type` (`pricing_tables`, `products`, `services`...). Injetado
  no prompt, sem embedding. **Use pra dados pequenos.**
- Tipo `mcp`: referencia `mcp_server_connections(id)` + `allowed_tools[]` opcional ([] = todas).

### RAG (`agent_knowledge_sources`, migration 022)
- Embeddings **Voyage** (voyage-3, 1024-dim). Chunk 512 tokens, overlap 64.
- `source_type`: `faq` | `document`. Retrieval top_k (default 3, range 1–10), distancia cosine 0.75.
- **Use pra documentos grandes / FAQ extenso.**

---

## 6. Humanizacao — `humanization_config` (migration 041)

| Campo | Default | Range | Efeito |
|---|---|---|---|
| `pause_keywords` | ["PAUSAR","HUMANO","STOP IA"] | — | Lead pausa a IA |
| `resume_keywords` | ["ATIVAR","IA ON","VOLTAR IA"] | — | Lead reativa |
| `auto_pause_minutes` | 30 | 0–1440 | Pausa IA quando operador responde (0=off) |
| `split_enabled` | false | — | Quebra resposta longa em varias msgs |
| `split_threshold_chars` | 200 | 50–1000 | Limite p/ quebrar |
| `split_delay_seconds` | 2 | 0–30 | Intervalo entre msgs |
| `business_hours_enabled` | false | — | So responde 9h–18h seg-sex (America/Sao_Paulo) |
| `after_hours_message` | — | — | Mensagem fora de horario (cooldown 6h) |

Normalizado em runtime (`humanization.ts:13-150`).

---

## 7. Validacao de resposta — `validation` (migration 101)

| Campo | Default | Limite |
|---|---|---|
| `enabled` | false | — |
| `max_chars` | — | 0–4000 (0=sem limite) |
| `one_question_only` | false | — |
| `block_empty_response` | true | — |
| `forbidden_phrases` | [] | max 50 itens, 200 chars cada |
| `blocked_promises` | [] | idem |
| `on_block` | — | `rewrite` \| `fallback` \| `pause_ai` \| `alert_only` |
| `fallback_message` | — | max 1000 chars |

Arquivo: `validation.ts:14-37`.

---

## 8. Followups e debounce

### Debounce (`debounce.ts`, migration 019)
- `debounce_window_ms` default 10000, range 0–60000. Agrega msgs fragmentadas em 1 run.
- Fila em `pending_messages`. Flush por cron (~2s) → `/api/ai-agent/debounce-flush`.
- 0 = responde na hora (OTP/pagamento). Maior = chats que digitam em pedacos.

### Followups (`followups.ts`, migration 027)
- Tabela `agent_followups`, **max 5 por agente**. Delay 1–720h (`delay_hours`) ou preset teste 5min.
- `message_type`: `text` (fixo) | `ai_generated` (IA escreve baseado no historico).
- `send_window_start/end` (default 08:00–18:00), `require_ai_active`, `is_enabled`, `order_index`.
- Gatilho: `last_inbound_message_at` + delay. Idempotente por (followup_id, conversation_id).
- Estado em `agent_followup_conversation_states` (waiting|eligible|sent|paused|cancelled|finished).

---

## 9. Guardrails — `guardrails` (JSONB)

> ⚠️ **ESTADO REAL (auditoria Flow Canvas, jul/2026) — a coluna `guardrails` é
> 100% IGNORADA pelo runtime, INCLUSIVE `allow_human_handoff`.** `stop_agent`/
> handoff SEMPRE funcionam (o handler não consulta o campo). Únicos usos vivos:
> toggle da UI (RulesTab) + export JSON. NÃO diga ao cliente/monte agente
> assumindo que qualquer campo daqui muda o comportamento.

| Campo | Default | Status | Significado real |
|---|---|---|---|
| `max_iterations` | 5 | 🔴 **LEGACY — não lido** | Runtime usa constante fixa `DEFAULT_MAX_ITERATIONS=20` (+ `MAX_LLM_TOOL_PINGPONG=5`) |
| `timeout_seconds` | 30 | 🔴 **LEGACY — não lido** | Timeout entre nós = 30s fixo; chamada OpenAI = **60s + 1 retry** (jul/2026) |
| `cost_ceiling_tokens` | 20000 | 🔴 **LEGACY — não lido** | Teto de custo REAL vem de `agent_cost_limits` + `agent_usage_daily` (não deste campo) |
| `allow_human_handoff` | true | 🔴 **NÃO enforçado (jul/2026)** | `stop_agent` funciona independente do valor; o campo é só UI/export |

**Limites reais hoje:**
- **Iterações / timeout:** constantes FIXAS do runner (não configuráveis por agente).
  Loop de 20 nós esgotado agora fecha o run como **`failed` (error_msg=hit_max_iterations)** — visível no Histórico.
- **Custo:** `assertWithinCostLimits()` lê `agent_cost_limits` (por agente/org, diário/mensal) + `agent_usage_daily`. Configurável no **Admin** (não nos guardrails).

Ligar os campos ao runtime = trabalho futuro (issue #499).

---

## 10. Multi-agente / roteamento

- **1 primario** por org (`is_primary=true`) = roteador de entrada (pega todo lead novo).
- **Secundarios** via `agent_entry_conditions` (migration 045). 6 tipos de condicao:
  `tag_match`, `segment_match`, `message_contains` (1a msg), `pipeline_stage_match`,
  `lead_status_match`, `channel_match` (whatsapp/instagram). Avaliacao OR, ordenada por
  `priority DESC, created_at ASC` (primeiro match ganha). Conversa fica "presa" no agente via
  `agent_conversations.config_id` (stickiness).
- **Intent router** (opcional, env `NATIVE_AI_INTENT_ROUTING=1`): se nenhuma condicao bate,
  classifica a 1a msg com gpt-4o-mini contra o `description` dos secundarios. Fallback → primario.
- **Transferencia agente→agente:** tool nativa `transfer_to_agent` (PR3, tool-presets.ts:106).
  Input: `target_agent_name` (ou `agent_config_id`) + `reason`. **Jul/2026: resolucao por nome e
  EXATA case-insensitive** (substring so com candidato unico; ambiguo = erro) — instrua a IA/config
  a usar o NOME EXATO do agente, nao um trecho. Runtime: troca `config_id`,
  zera `current_node_id` (entra pelo entry node do novo flow), `ai_control_epoch +1` (invalida runs
  em voo), **preserva** `history_summary` e `variables`, cancela follow-ups do anterior, audita em
  `agent_transfers` (migration 188). Alvo precisa estar `active` e ter flow.
- **Saidas distintas:** `transfer_to_agent` (→ outro agente IA) · `transfer_to_user` (→ humano,
  seta `human_handoff_at`) · `stop_agent` (pausa, humano retoma) · `close_conversation` (encerra).
- **1 flow por agente** (`agent_flows.agent_config_id`). Sem chain direta — handoff so via `transfer_to_agent`.
- Secundarios: sem limite no DB; pratico 2–5 por org. `pause_segment_ids`: lead nesses segmentos → agente pula.
- Handler: `lib/ai-agent/tools/transfer-to-agent.ts`; routing: `executor.ts` (pickAgentForLead);
  condicoes: `packages/shared/src/ai-agent/entry-conditions.ts`.

---

## 11. Flow canvas (`agent_flows`, migration 054)

Nos: `entry`, `ai_agent`, `action`, `condition`. Gatilhos de entrada: `conversation_started`,
`keyword_match`, `segment_entered`, `pipeline_stage_entered`, `appointment_created`,
`appointment_confirmed`. Edges: `default` | `tool_success:<tool>` | `<handle>` (via `emit_event`).
Max iteracoes do runner: 20. `enabled_tools` (JSONB) é a lista base do flow —
**legacy/secundário**, NÃO a fonte principal de tools (ver §4: tools do LLM vêm de
`agent_tools.is_enabled` auto-incluído; MCP é a exceção que ainda depende de `enabled_tools`).

### 11.1 Atualizações jul/2026 (auditoria Flow Canvas, PRs #516-518)

- **"Criar agendamento" (action node) agora é RELATIVO**: `offset_days` (0–365) +
  `time_of_day` ("HH:mm") no fuso da org — "daqui a 2 dias às 14:00". Runtime resolve a cada
  execução; horário de hoje já passado rola pro dia seguinte. `start_at` absoluto (legado)
  segue aceito mas é ARMADILHA (todo lead no mesmo horário; passada a data, falha pra sempre) —
  o form mostra aviso + botão de migrar. **Sempre monte flows novos com o relativo.**
- **Card novo "Enviar template fixo"** (`send_template_message`) na paleta — envia template
  `fixed_response` sem IA (antes o runtime existia mas o card não).
- **Nó de IA expõe campos avançados**: `model` por passo (override do modelo do agente),
  `required_fields` (chips Nome/Telefone/E-mail + campos custom) com saídas de
  completo/incompleto. Edges `tool_success:<tool>` são VÁLIDAS na validação (antes falso aviso).
- **Conditions**: `lead_custom_field_equals` referencia por **`field_key`** (slug estável;
  `field_name` legado aceito); `has_tag` é case-insensitive. Ramo escolhido sem edge deixa
  rastro (guardrail `condition_dead_branch`), não é mais fim mudo.
- **Triggers de agenda disparam SOMENTE quando a IA cria/confirma** (tool/ação/tap no menu) —
  criação/confirmação manual na Agenda NÃO dispara. `keyword_match` sem match ABSORVE a
  mensagem (lead sem resposta) — use só em agente secundário dedicado; keywords vazias = warning.
- **Stage-entry no bulk**: o diálogo único de lote dispara "Entrou em etapa" quando a flag org
  `bulk_stage_entry_automation=true` (default OFF) e ≤50 leads — paridade com o bulk do Kanban.
- **Tap do menu de horários funciona no caminho NATIVO** (booking determinístico) e o menu
  enviado fica VISÍVEL no chat do CRM (persistido em messages).
- **Importar fluxo (P1A)**: botão "Importar fluxo" no toolbar do canvas — só `persia.flow`
  schema v1, preview antes de aplicar, IDs regenerados, refs de outra conta bloqueadas/limpas.
  Exportar fluxo inclui `reference_names` (id→nome de etapas/segmentações/atendentes).

---

## 12. Auditoria / observabilidade

| Tabela | Conteudo |
|---|---|
| `agent_runs` | 1 por execucao: status, model, tokens_in/out, cost_usd_cents, duration_ms, is_test. **Jul/2026: flows por evento CRM (stage/segment/agenda) TAMBÉM geram run** (antes eram invisíveis) |
| `agent_steps` | 1 por chamada LLM/tool/guardrail/edge: step_type, input, output. **Jul/2026: LIGADO por default** (`AGENT_STEP_AUDIT !== "0"`; antes era opt-in que ninguém setava → AuditTab sempre vazio). `edge_traversed` persiste o caminho do grafo |
| `agent_conversations` | Estado runtime: current_node_id, history_summary, variables, human_handoff_at |

Filtre `is_test=true` (runs do simulador) dos dashboards. "Por que o agente fez X com o lead Y?"
agora é respondível: AuditTab mostra os passos (LLM/tools/guardrails/caminho do grafo) por run.

---

## 13. Arquivos-chave

- Tipos: `packages/shared/src/ai-agent/types.ts`, `flow.ts`, `entry-conditions.ts`
- Compilacao: `structured-prompt.ts`, `humanization.ts`, `validation.ts`, `debounce.ts`, `followups.ts`, `cost.ts`, `tool-presets.ts`
- Actions: `apps/crm/src/actions/ai-agent/{configs,tools,followups,knowledge,entry-conditions,tester}.ts`
- UI: `apps/crm/src/app/(dashboard)/automations/agents/[id]/{page,agent-editor-client}.tsx`, `agents-list-client.tsx`
- Runtime: `apps/crm/src/lib/ai-agent/{executor,flow/runner,flow/openai-runtime,tools/registry,summarization}.ts`
- Migrations: `apps/crm/supabase/migrations/017..188_ai_agent_*.sql`

---

## 14. Gotchas / licoes de campo (jun/2026 — aprendido na pratica)

Coisas que travam de verdade ao montar um agente, em ordem de quanto custam tempo:

1. **Mudou JSON no PC ≠ mudou no agente.** Regras/Roteiro/Templates so valem apos
   **Importar JSON (Substituir) + Salvar o agente** no editor. Testar sem reimportar e o erro nº 1.
2. **Simulador NAO chama webhook tool.** Em dry-run o runtime retorna stub `{simulated:true}`
   — nunca bate no n8n nem traz valor real. Webhook/MCP so executam em **mensagem real**.
   Pra testar cotacao via tool, use o WhatsApp real, nao o Simulador.
   - **Jul/2026: o Tester agora TEM histórico de conversa de verdade** — o transcript é
     persistido (messages do lead Tester) e cada turno vê os anteriores + summary, igual à
     produção. Antes cada turno via só a mensagem atual (o rótulo "conversa fiel" mentia).
     "Resetar" limpa o transcript.
   - **Jul/2026: o Tester do ADMIN funciona** — a rota `/api/ai-agent/tester` aceita
     `Bearer CRM_API_SECRET` + `org_id` (o "PR 2b"); exige o secret IGUAL nos dois serviços
     do EasyPanel. Antes o admin mandava o Bearer, a rota ignorava e sempre falhava.
3. **Criar a tool ≠ tool disponivel pro LLM.** Fonte VIVA: `agent_tools.is_enabled=true`
   (native + n8n_webhook sao AUTO-INCLUIDAS pelo runner). `enabled_tools` do flow e
   legacy/secundario — a UNICA coisa que ainda depende dele e tool **MCP** (o auto-include
   nao cobre `execution_mode='mcp'`). Sintoma de tool ausente: agente diz "vou verificar".
   - **Onde se LIGA uma tool (UI real, jul/2026):** card **"Ferramentas do agente"**
     (`NativeToolsCard` — substituiu o `QuickToolsCard`, removido no #510) na aba **Regras**.
     **Sempre visivel, NAO gated por flag.** Toggles (lista curada): Agendar reuniao
     (`offer_appointment_slots`) / Cancelar / Reagendar / Confirmar / Etiquetar lead / Mover no
     funil / Enviar midia. Cada toggle chama `setNativeToolEnabled` (cria/liga a linha em
     `agent_tools`; caller religado no #502 P1). **Fora do card:** `stop_agent`/`transfer_*` (no de
     canvas OU linha direta em `agent_tools`), `trigger_notification` (tela Notificacoes).
     `DecisionIntelligenceModal` = codigo morto. A flag `native_agent_tools_ui` so controla criar
     tool de **webhook** (nao afeta runtime).
   - **Mencionar com `@` no roteiro NAO habilita** — o dropdown do `@` so lista tools JA
     habilitadas (`RulesTab.tsx`: `tools.filter(is_enabled)`). Se a tool nao aparece no `@`, ela
     nao foi ligada no card (ou o preset esta gated — ver abaixo).
   - **Gate de PR:** `setNativeToolEnabled`/`createToolFromPreset` so aceitam presets cujo
     `shipped_in_pr` esta em `ENABLED_PRESET_PRS` (`apps/crm/src/actions/ai-agent/tools.ts`).
     Preset novo cujo PR nao esta no set → erro "disponivel apenas em <PR>". Ao shippar preset,
     adicionar o PR la (jun/2026: `PR-AGENDA-COMPLETE` incluido p/ destravar `offer_appointment_slots`).
4. **UI de tool webhook custom esta atras de feature flag** `native_agent_tools_ui` (default OFF,
   feature-flags.ts). Sem a flag, a aba Ferramentas e placeholder. O componente
   (`CustomWebhookToolSheet`) existe mas pode nao estar plugado. Allowlist de hostname e obrigatoria
   (org settings) e o resolve so IP publico (bloqueia IP privado/local → n8n precisa de dominio publico HTTPS:443).
5. **HMAC do webhook custom:** header `X-Persia-Signature: sha256=...` (secret + timestamp). O secret
   vai NOS DOIS lados (CRM assina, n8n valida). So no CRM = URL exposta (n8n nao valida).
6. **Prompt manda ler fonte OU chamar tool — escolha um.** Se as regras dizem "consulte a tabela",
   o agente le a fonte estruturada e NAO chama a tool de cotacao. Pra usar tool, as regras/fases
   precisam dizer "chame a ferramenta X". Referencie tools/fontes em backticks (`nome`) — o editor
   reconhece via @-mention.
7. **Fonte estruturada = dado que o agente LE; Tool = acao que ele EXECUTA.** Nao cadastre o schema
   de uma tool como fonte estruturada (polui contexto, nao serve).
8. **Erro 500 "Server Components render" ao criar tool:** mensagem generica esconde o real; o
   `digest` esta no log do servidor. Costuma ser a tela re-renderizando apos salvar (a tool ate
   foi criada — recarregue e confira) ou migration desatualizada no ambiente.
9. **Fallback seguro:** quando a UI de tools/canvas esta capenga, o caminho confiavel e
   **fonte estruturada** (preco/regra no prompt) — funciona sem depender do allowlist/webhook.
   A tool de cotacao e o "ideal" so quando a plataforma suporta de ponta a ponta.

---

## 15. Consumir um EXPORT JSON do agente (schema V1) — decompor pros blocos

Desde jul/2026 o CRM exporta a config do agente como JSON seguro (read-only, sem secrets).
Sao 3 artefatos, cada um com `schema_version` (hoje `1`; se vier `> 1`, o mapa abaixo pode estar
defasado — avise). O CRM roda `findSecretLeaks`/`assertNoSecrets` no servidor E no client antes de
sair, entao o JSON **nunca traz** `webhook_secret`/token/MCP auth.

| Artefato | `kind` | Onde exporta (produto) | Pra que serve |
|---|---|---|---|
| Agente | `persia.agent` | aba Historico → "Exportar agente" | clonar/versionar/recriar um agente |
| Contexto p/ IA | `persia.agent_context` | aba Historico → "Exportar contexto para IA" | recursos REAIS da org p/ montar agente compativel |
| Fluxo | `persia.flow` | canvas → botao "Exportar fluxo" | topologia do canvas (nodes/edges/handles) |

### 15.1 O CONTEXTO e a fonte de verdade da org (melhor que os snapshots jun/2026)
Quando o usuario colar um `persia.agent_context`, ele traz os valores REAIS e ATUAIS daquela org —
use direto, **sem chutar e sem o aviso "jun/2026"**:
- `org_resources.pipelines[].stages[]` (name + outcome) → nomes EXATOS p/ `move_pipeline_stage`.
- `org_resources.tags[].name` → tags que EXISTEM p/ `add_tag`/`remove_tag` (nao invente fora dessa lista).
- `org_resources.agenda_services[]` → `slug`/`name`/`duration_minutes`/`professionals[]` p/ agenda nativa.
- `org_resources.lead_custom_fields[]` → `key` reais p/ `set_lead_custom_field` (se vier `[]`, a tool e inutil ate criar campos).
- `native_tools[]` → tools nativas DISPONIVEIS com `input_schema` + `when_to_use` (catalogo VIVO — melhor que a secao 4).
- `canvas_action_types[]` → action nodes do canvas com `required_fields`.
- `webhook_tools[]` → tools custom (n8n) com `name`/`description`/`input_schema` (SEM secret).
- `rules[]` → invariantes de arquitetura (structured e a fonte; enabled_tools e legacy; so `allow_human_handoff` e real; etc).
- `products_services` → catalogo oficial; hoje volta `{items:[], note}` (nao ha catalogo no CRM — use `agenda_services`).

### 15.2 Decompor um `persia.agent` de volta pros blocos importaveis
O export JUNTA tudo num objeto; o EDITOR importa POR BLOCO (secao 3.1). Nunca cole o `persia.agent`
inteiro no "Importar JSON" — os validadores por bloco rejeitam. Mapa de decomposicao:

| No export (`persia.agent`) | Vira no editor | Como entra |
|---|---|---|
| `agent_config.structured_prompt_config.identity` (6 campos) | Cadastro | digitar |
| `…structured_prompt_config.tone` + `.personality_traits` | Personalidade | digitar (preset + chips) |
| `…structured_prompt_config.master_prompt` | Apresentacao | digitar (textarea) |
| `…structured_prompt_config.commercial_rules` | Roteiro | **Importar JSON** (array; `id` ja vem, e opcional) |
| `…structured_prompt_config.prohibited_actions` | Regras Gerais | **Importar JSON** (array de strings) |
| `agent_config.message_templates` | Templates | **Importar JSON** (array; `no_split` e ignorado) |
| `agent_config.structured_sources` | Fontes estruturadas | modal, 1 por vez |
| `agent.tools[]` (SO os `is_enabled:true`) | Ferramentas | ligar no card/aba (secao 3.1/4) |
| `agent_config.humanization_config` / `validation_config` / `debounce_window_ms` | Knobs | campos |
| `agent_config.guardrails.allow_human_handoff` | Guardrail | so ESSE e real (os outros 3 sao legacy) |
| `agent_config.new_lead_stage` / `on_appointment_created_stage` (StageRef) | knobs de etapa | por nome (secao 1) |
| `agent.flow` (nodes/edges/`enabled_tool_names`) | Canvas | secao 11 + 15.3 |

> Entregue os blocos SEPARADOS (roteiro.json, regras.json, templates.json) + os campos manuais em
> texto — igual a secao 3.4. O export so poupa o trabalho de ESCREVER: voce recorta dele, valida
> contra os shapes da secao 3.3, e entrega no formato de sempre.

### 15.3 Caveats ao recriar a partir de um export
- **`system_prompt_preview` e SO PREVIEW** — NAO cole como prompt. Reconstrua do `structured_prompt_config`
  (o servidor recompila o `system_prompt` no save). Ver #504 / secao 3.
- **Secrets foram removidos:** `tools[].webhook_secret` e sempre `null`. Ao recriar uma tool
  `n8n_webhook`/`mcp`, o usuario RECADASTRA o secret/HMAC nos dois lados (secao 14.5).
- **`flow.enabled_tool_names` e por NOME** (nao id) — ligue as tools pelo nome no destino.
- **Tools nativas nao "importam"** — sao presets; ligue os toggles equivalentes (secao 4/14.3).
- **Importar FLUXO ja existe no produto (P1A, jul/2026)**: botao "Importar fluxo" no toolbar do
  canvas — aceita so `persia.flow` schema v1, mostra preview (nos/conexoes/acoes/tools/avisos),
  regenera TODOS os ids ao aplicar e salva pelo saveFlow normal. Referencias de OUTRA conta:
  entrada estrangeira = erro bloqueante; refs em conditions/actions sao limpas + aviso. O export
  de fluxo agora traz `reference_names` (id→nome de etapas/segmentacoes/atendentes).
  **Importar AGENTE COMPLETO continua manual**: voce decompoe o export (tabela 15.2) e o usuario
  cola bloco a bloco no editor (Roteiro/Regras/Templates) + digita os campos manuais.

---

## 16. Licoes de campo (jul/2026) — flow+emit_event e higiene de prompt

Aprendizados de debug de agentes em producao. Sao os erros que mais custam tempo em agente
flow+emit_event e em higiene de prompt. (Genericos — valem pra qualquer cliente.)

1. **Modo canvas/emit_event: a IA deve ter SO `emit_event`.** Quando o no `ai_agent` tem
   `instructions[]` (roteamento), NAO deixe tools nativas de acao/terminais ligadas como tool do
   LLM (`stop_agent`, `transfer_*`, `add_tag`, `move_pipeline_stage`, `offer_appointment_slots`).
   O modelo confunde "avancar" (emit_event) com "concluir" (stop_agent) e chama a errada. **Sintoma
   classico:** `stop_agent` com `reason` = nome de um handle do fluxo (ex:
   `reason:"lead_qualificado"`), encerrando o atendimento ANTES do passo de conteudo daquele turno.
   Acoes vem dos nos de acao; a IA so emite eventos. (Correcao de raiz e de runtime.)

2. **Cadeia de acao = DEAD-END; nunca volte a edge pro no de IA.** Depois de `emit_event → no de
   acao`, a cadeia deve TERMINAR num no de acao. O runtime reseta `current_node_id` pra null
   (`shouldResetCurrentNodeId`: reset quando termina em action/condition) e a conversa retoma pelo
   entry na proxima mensagem — a IA NAO fica muda. Puxar uma edge do no de acao DE VOLTA pro no de
   IA = **loop infinito**: a IA reentra, `emit_event` e reativado, ela reemite o mesmo handle (a
   condicao continua verdadeira) -> estoura o limite de nos -> run `failed` (`hit_max_iterations`).
   A protecao anti-reemissao so vale DENTRO de um turno da IA, nao atravessa a reentrada.

3. **Um motor so pras acoes de CRM (funil/tags/agenda).** Ou **canvas** (emit_event -> action node)
   OU a **IA chamando** as tools (`add_tag`/`move_pipeline_stage`...) pelo roteiro. Rodar os dois
   briga (executa 2x / um desfaz o outro). Se for canvas: tire as instrucoes de tool do roteiro e
   deixe a IA so com emit_event. Se for tool: flow minimo (entry -> ai_agent) e o roteiro manda
   chamar as tools.

4. **Ler fonte OU chamar tool (reforco do #6).** Uma webhook/MCP tool com descricao "use SEMPRE
   para X" vence o "leia a fonte Y" do prompt. Se escolheu a **fonte estruturada**, DESLIGUE a tool
   concorrente — senao a IA chama a tool (que pode estar quebrada) e ignora a fonte. Ler
   structured_source e o caminho confiavel: injetada no prompt, sem rede/tool, roda no Simulador.

5. **Higiene de prompt: zero duplicacao entre as 3 camadas.** `compileStructuredPrompt` concatena
   master_prompt + commercial_rules + prohibited_actions no `system_prompt` final. Conteudo
   repetido = mais tokens de entrada = mais lento (reasoning reprocessa tudo por chamada).
   **Principio:** master_prompt = so persona + missao + tom (NAO narrar o fluxo); fluxo = so nas
   fases (commercial_rules); regras = so em prohibited_actions, cada uma UMA vez (juntar formatacao,
   duplicatas de dominio, etc.). Cuidado com message_templates re-encodando as fases.

6. **Conhecimento volatil/datado vive na FONTE, nao nas regras.** Precos, promocoes, tabelas e
   condicoes com validade mudam periodicamente. Em prohibited_actions viram regra vencida quando a
   data passa (ex: promo do mes anterior ainda no ar). Deixe numa `structured_source` e **troque a
   fonte**, nao o prompt. Ao trocar a fonte, **varra roteiro/regras por nomes de tabela/campo
   antigos** — se a estrutura da fonte mudou, as referencias viram ponteiros mortos.

7. **Debug via `agent_steps` (AuditTab).** O audit mostra a INTENCAO: `emit_event {handle_name}` vs
   `stop_agent {reason}`. Um `reason` que e nome de handle denuncia a confusao do item 1. Use pra
   descobrir se a IA roteou, chamou tool errada, ou encerrou cedo.

8. **Metodo de diagnostico: teste real + audit ANTES de teorizar.** Hipotese sem evidencia leva a
   culpar o componente errado (ex: culpar o roteamento quando o vilao e uma tool concorrente).
   Rode um caso real (WhatsApp real, nao so Simulador), leia os `agent_steps`, e so entao conclua.
