# Prompt de triagem

Você é um revisor de skills. Classifique o candidato abaixo.

Candidato: "Sempre responder em portugues do Brasil"

Responda EXATAMENTE neste formato:

1. Reutilização (repete em vários prompts/dias?): SIM/NÃO + 1 linha
2. Procedimento não óbvio (tem um "como" específico?): SIM/NÃO + 1 linha
3. Estabilidade (dura semanas/meses?): SIM/NÃO + 1 linha
4. Veto de segurança/estado vivo (secret? dado em tempo real?): SIM/NÃO + 1 linha

Veredito:

- Se 1–3 = SIM e 4 = NÃO → "VIRA SKILL" e diga o nível sugerido:
  corpo (julgamento curto) / references (material longo) / scripts (passo
  determinístico).
- Caso contrário → "NÃO VIRA" e aponte o destino certo:
  CLAUDE.md / linter / MCP-ou-tool / web / prompt único / secrets manager.

Seja decisivo. Uma linha por item. Sem rodeios.
