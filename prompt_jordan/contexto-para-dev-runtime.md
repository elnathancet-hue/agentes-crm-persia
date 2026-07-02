# Contexto para o time/IA que desenvolve o CRM Persia — bug de runtime no agente de IA

> Documento de handoff. Descreve um comportamento REPRODUZÍVEL do runtime do agente nativo
> (flow canvas + `emit_event`) observado em produção com o agente "Jordan" (vendas de plano de
> saúde). Objetivo: dar contexto suficiente para um desenvolvedor/IA agir no monorepo
> (`apps/crm/src/lib/ai-agent/`) sem precisar do histórico da conversa.

## 1. Setup do agente
- Agente nativo com **flow canvas** (`agent_flows`). O nó `ai_agent` tem `instructions[]`
  (handles nomeados) → o runtime auto-força a tool **`emit_event`** para rotear.
- Preço vem de **fonte estruturada** (`structured_sources` tipo json, "Humana Saúde — Tabela de
  preços") injetada no prompt. O roteiro manda a IA **ler a tabela** e apresentar a cotação.
- Funil/tags/agenda são **nós de ação** disparados pelos handles (`add_tag`,
  `move_pipeline_stage`, `offer_appointment_slots`, `stop_agent`).

## 2. O que FUNCIONA (confirmado)
- Ler a fonte estruturada e cotar: a IA gerou a cotação com valores **idênticos** à tabela
  (faixa 29–33, PF sem obstetrícia). Ler `structured_sources` do prompt é confiável.
- Roteamento simples por `emit_event`: handles `contato` e `qualificado` dispararam certo e o
  card moveu para "Contato" com a tag "Novo Lead".

## 3. BUG observado (reproduzível)
Depois de qualificar (idade + perfil + obstetrícia), no passo em que deveria **apresentar a
cotação**, a IA às vezes **chama `stop_agent` em vez de `emit_event`** — pausando o agente
(`human_handoff_at`) **antes de cotar**. O card fica em "Contato", "IA pausada", e o lead nunca
recebe os valores.

**Evidência (agent_steps de runs reais):**
```
emit_event  { handle_name: "qualificado", reason: "Perfil definido: PF adulto 33 anos, sem obstetrícia" }  ✅
stop_agent  { reason: "cotacao_enviada", human_handoff_at: "now", handoff_notification:{sent:false} }        ❌
```
O `reason` do `stop_agent` é **literalmente o nome de um handle** (`cotacao_enviada`). Ou seja: a
IA QUERIA avançar pelo fluxo (emit_event("cotacao_enviada")) mas **chamou a tool errada**
(`stop_agent`). Em outro run, o mesmo efeito: `perfil_qualificado` → handoff, sem cotar.

## 4. Causa provável (nível de runtime)
**Confusão de ferramentas entre `emit_event` (avançar) e tools terminais nativas (`stop_agent`).**
Fatores que contribuem:
1. **Auto-include de tools nativas.** O runner auto-inclui toda tool `native`/`n8n_webhook` com
   `is_enabled=true` (`runner.ts` ~L345, `loadEnabledTools`). Então, além do `emit_event`, a IA
   recebe `stop_agent`, `add_tag`, `move_pipeline_stage`, etc. como tools chamáveis — mesmo num
   fluxo em que essas ações são feitas por **nós de ação**, não pela IA.
2. **Framing do `emit_event`.** A descrição é *"Mandatory: call this tool to ADVANCE the
   conversation through the flow"*. Combinado com `stop_agent` disponível, o modelo às vezes pega
   `stop_agent` como forma de "avançar/concluir" — e o `reason` denuncia que ele queria o handle.
3. **`stop_agent` é terminal.** `terminalHandlerFired` (`runner.ts` ~L1420) encerra o run assim
   que `stop_agent` dispara → a pausa acontece imediatamente, antes do passo de conteúdo (cotar).

## 5. Onde olhar / ideias de correção (para avaliação do time)
- **`apps/crm/src/lib/ai-agent/flow/runner.ts`**
  - `loadEnabledTools` / auto-include (~L326–360): considerar **NÃO expor tools nativas terminais/
    de ação** (`stop_agent`, `transfer_to_*`, `add_tag`, `move_pipeline_stage`,
    `offer_appointment_slots`) ao LLM **quando o nó `ai_agent` usa `instructions[]`/emit_event** —
    nesse modo, ação = nó de ação; a IA só deveria ter `emit_event`. Isso elimina a confusão na raiz.
  - Emissão/roteamento (~L1435–1500) e `terminalHandlerFired` (~L1420): alternativa/defensivo —
    se `stop_agent` for chamado com `reason` que **casa com um `output_handle` existente** do nó,
    **tratar como `emit_event(reason)`** em vez de encerrar (ou pelo menos logar um guardrail
    `terminal_tool_misused_as_route` e não pausar).
- **Prompt de roteamento** (a seção "ROUTING EVENTS / EVENTS TO EMIT" injetada): reforçar a
  separação — *"para AVANÇAR use SOMENTE emit_event; NUNCA use stop_agent/transfer para avançar"*.
- **Descrição do `emit_event`**: trocar "ADVANCE" por algo que não sugira "concluir", e deixar
  explícito que emitir um evento **não encerra** o atendimento.

## 6. Causa secundária JÁ resolvida (registro)
Antes, a IA "não lia a fonte" porque havia uma **webhook tool `cotar_plano`** habilitada, cuja
descrição dizia *"use SEMPRE para preços, nunca de memória"*. Com ela ligada, a IA chamava o
webhook (que estava quebrado) em vez de ler a `structured_source`. **Desligar a tool** resolveu.
→ Sugestão de guardrail de produto: avisar quando uma tool custom instrui "sempre usar para X"
enquanto o prompt/estrutura também manda "ler a fonte Y" (conflito ler-fonte-vs-chamar-tool).

## 7. Workaround atual (nível de config, sem mexer no código)
- Deixar a IA **apenas com `emit_event`** (desligar `stop_agent` e os toggles de add_tag/mover/
  agendar como tools do LLM). Ações continuam pelos nós de ação.
- Regras no prompt: "sempre cotar depois de idade+perfil+obstetrícia; nunca usar stop_agent para
  avançar/depois de cotar".
- Esse workaround **não** é confiável a 100% enquanto o runtime expuser as tools terminais ao LLM
  no modo emit_event — daí este documento.
```
Resumo de uma linha: no modo flow+emit_event, o runtime expõe tools nativas terminais
(stop_agent) ao LLM, que as confunde com "avançar" e pausa o atendimento antes do passo de
conteúdo (cotar). Correção de raiz: não expor tools de ação/terminais ao LLM quando o nó usa
emit_event.
```
