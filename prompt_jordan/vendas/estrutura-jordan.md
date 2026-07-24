# Jordan — Estrutura executiva (conta de produção)

Visão de negócio: cada **etapa do cliente**, a **ação do Jordan (IA)** e o que acontece **no CRM**
(funil + tag). O Jordan roda em **3 motores** que se dividem:

- **Roteiro** (conversa): conduz o atendimento e cota lendo as tabelas de preço.
- **Canvas** (automação): move o funil e põe tags via eventos que a IA emite.
- **Fontes** (dados): tabelas de preço PF/PME + promoção de julho + rede credenciada.

> Escopo deste agente = **VENDAS** (leads novos). O atendimento a **clientes ativos**
> (boleto, carteirinha, autorização, cancelamento…) fica num **agente de Suporte separado**.

---

## A jornada do cliente (de ponta a ponta)

| # | Momento do cliente | O que o lead faz | O que o Jordan (IA) faz | Evento | ➜ Funil | ➜ Tag |
|---|---|---|---|---|---|---|
| 0 | **Chega** | Manda "oi" ou pergunta sobre plano | Cumprimenta, pede a idade (aceita várias) *(Fase 1)* | — | **Novo** | — |
| 1 | **Informa a idade** | Diz a(s) idade(s) | Registra; se 0–17, trata como PF *(Fases 2–3)* | `contato` | ➜ **Coleta de Dados** | **NovoLead** |
| 2 | **Diz a profissão** | Profissão/atividade + vínculo de classe | Pergunta profissão; avalia adesão *(Fases 4–5)* | — | *(Coleta de Dados)* | — |
| 3a | **É elegível a adesão** | Confirma diploma/conselho/sindicato | Perfil Coletivo por Adesão *(Fase 5)* | `qualificado` | *(Coleta de Dados)* | **Coletivo por adesão** |
| 3b | **Não é adesão** | Tem CNPJ/MEI? | PJ se sim; PF se não; PF adulto → obstetrícia *(Fases 7–8)* | `qualificado` | *(Coleta de Dados)* | **Pessoa jurídica ou MEI** / **Pessoa física** |
| 4 | **Recebe a cotação** | Aguarda os valores | Lê a tabela e apresenta Vital + Superior, **só Copay Básica**, enfermaria e apartamento + promo *(Fases 6/9/10)* | `cotacao_enviada` | ➜ **Cotação Enviada** | — |
| 5 | **Tira dúvidas** | Rede, cobertura, coparticipação, carência | Responde pela fonte (rede = fonte de rede credenciada; carência = "já tem outro plano?") *(Fase 11)* | — | *(Cotação Enviada)* | — |
| 6 | **Objeta** | "Tá caro", coparticipação, rede, carência | Trata a objeção com opção real *(Fases 12–15)* | `objecao` | ➜ **Em negociação / objeção** | **Preço** / **Coparticipação** |
| 7 | **Some** | Não responde | Follow-ups contextuais 1–5 *(Fase 16)*; após o 5º sem resposta | `sem_resposta` | ➜ **Parou de responder** | **Sem resposta** |
| 8 | **Escolhe** | "Quero esse", "fechado" | Confirma a escolha (recap) *(Fase 17)* e pede documentos *(Fase 18)* | `documentacao` | ➜ **Documentação** | — |
| 9 | **Envia documentos** | Manda RG, CPF, comprovantes | Confere, confirma e-mail e informa envio do contrato *(Fase 19)* | `contrato_enviado` | ➜ **Contrato enviado** | — |
| 10 | **Assina / ativa** | Assina o contrato | Um atendente humano acompanha a ativação | *(manual)* | ➜ **Negocio Fechado** | — |

### Saídas de encerramento (a IA para e passa pra humano)
| Situação | O que o Jordan faz | Evento | ➜ Funil | ➜ Tag |
|---|---|---|---|---|
| **Não quer / fora do assunto** | "Certo, já já damos continuidade por aqui" e encerra *(Fase 21)* | `lead_perdido` | ➜ **Negocio Descartado** | **Desqualificado** |
| **Reativação / pediu humano** | Coleta nome + nascimento (reativação) ou passa pra pessoa; encerra *(Fase 20)* | `encerrar` | *(sem mover)* | — |

---

## O funil, em ordem
```
Novo ─► Coleta de Dados ─► Cotação Enviada ─► Documentação ─► Contrato enviado ─► Negocio Fechado ✅
   │                            │
   │                            ├─► Em negociação / objeção  (objeção; volta pra cotação ao resolver)
   │                            └─► Parou de responder  (5 follow-ups sem resposta)
   └────────────────────────► Negocio Descartado ❌ (lead perdido)
```
**Etapas novas a criar no CRM:** *Em negociação / objeção*, *Contrato enviado*, *Parou de responder*.

---

## Perfis e tags
- **Tags azuis de perfil (uma por lead):** Coletivo por adesão · Pessoa jurídica ou MEI · Pessoa física.
- **Tags laranja de objeção:** Preço · Coparticipação.
- **Tag de inatividade:** Sem resposta (após 5 follow-ups).
- **Encerramento:** Desqualificado (lead perdido).

---

## Quem faz o quê (divisão de responsabilidade)
| Motor | Cuida de | Não cuida de |
|---|---|---|
| **Roteiro** (structured prompt) | conduzir a conversa; cotar lendo a tabela | mover funil / pôr tag |
| **Canvas** (fluxo + eventos) | mover no funil e etiquetar (via `emit_event` → nós de ação) | conversar |
| **Fontes estruturadas** | preços PF/PME + promoção de julho + rede credenciada | — |

> A IA só emite **eventos** (`emit_event`); as ações de CRM são feitas pelos **nós do canvas**.
> No agente, deixe habilitada só a ferramenta `emit_event`.

---

## O que o Jordan NUNCA faz (guardrails principais)
- Nunca **inventa** valor, carência ou rede — só usa as fontes; se não tem, "vou verificar".
- Nunca **pausa/encerra antes de cotar** — cotar é sempre o próximo passo após qualificar.
- Nunca apresenta **Copay Completa** nos quotes — a cotação é só em **Copay Básica**.
- Nunca **mistura** tabelas PF e PJ; adesão usa a tabela **PME I**.
- Nunca diz que é **IA** nem que vai **transferir**.
- Nunca apresenta o **valor com desconto** como se fosse a mensalidade fixa (o desconto é só de adesão).
- Uma pergunta por mensagem; sem travessão; formatação WhatsApp.

---

## Dados vigentes (julho/2026)
- **Preço** cotado: `valor_combo_essencial` (a mensalidade que a Humana comercializa), **só Copay Básica**, enfermaria e apartamento. Linhas: **Vital** e **Superior** (PF; PME I para PJ e Adesão). Nunca usar `valor_saude`/`valor_combo_odonto_pleno`, e nunca mencionar odonto ao cotar.
- **Promoção (até 31/07):** PF 20% nas 4 primeiras (Básica); PJ/PME 30% nas 6 primeiras. Para PF, não ofertar a promoção da Completa.
- **Sem** isenção de coparticipação e **sem** carência zero (eram só de junho).
- **Adesão** reutiliza a tabela **PME I** (Coletivo Empresarial).
- **Rede credenciada:** fonte própria (cidades + hospitais por linha, PF vs PJ/Adesão).
