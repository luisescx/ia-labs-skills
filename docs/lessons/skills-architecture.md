# Arquitetura de uma Skill

---

## 1. O que é uma Skill

Uma Skill é uma **pasta no sistema de arquivos** que empacota instruções, metadados e recursos opcionais (scripts, referências, templates). Ela não é uma função nem um código — é conhecimento procedural que o modelo carrega **sob demanda**, quando o contexto da conversa bate com o que ela se propõe a fazer.

A diferença para um prompt: o prompt é instrução pontual, de conversa. A Skill é reutilizável, vive no disco e é descoberta automaticamente.

### Estrutura vista na aula

```
.claude/skills/
└── team-code-review/
    ├── SKILL.md          ← obrigatório (front matter + corpo)
    ├── reference/        ← contexto detalhado, lido sob demanda
    ├── scripts/          ← execução determinística via bash
    └── eval/             ← testes/validação da skill
```

O `SKILL.md` é o único arquivo obrigatório. As demais pastas existem por causa do **Progressive Disclosure** — e é isso que a próxima seção explica.

---

## 2. Front Matter

Bloco YAML **sempre no topo** do `SKILL.md`. É o cartão de visitas da Skill.

```yaml
---
name: team-code-review
description: Executa code review padronizado do time. Use quando o usuário pedir code review, revisão de PR ou análise de diff.
---
```

### Os dois campos obrigatórios

| Campo         | Papel                                 | Requisitos oficiais                                                                                                                   |
| ------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | Padrão de **identidade**              | Máx. 64 caracteres; apenas minúsculas, números e hífens; sem tags XML; não pode conter as palavras reservadas "anthropic" ou "claude" |
| `description` | Padrão de **disparo** (classificador) | Não pode ser vazia; máx. 1024 caracteres; sem tags XML                                                                                |

> **A `description` é o coração do roteamento.** Ela não é uma descrição decorativa — funciona como um **classificador**. É lendo essa frase que o modelo decide chamar ou não chamar a Skill. Por isso ela precisa conter **o que a Skill faz** _e_ **quando usá-la**.

Vale reforçar um ponto dito na aula: o CLI (Claude Code) apenas dispara. **Quem toma a decisão é o modelo**, com base no Nível 1.

### Propriedades opcionais (por padrão de intenção)

Todas opcionais — use apenas o que fizer sentido para a sua Skill.

**Padrão de invocação — quem/quando pode chamar**

- `disable-model-invocation` — impede o CLI de carregar a Skill automaticamente. Ela só roda via slash command (`/team-code-review`).

**Padrão de ferramenta — foco em segurança**

- `allowed-tools` — tools que o CLI pode usar sem pedir permissão.
- `disallowed-tools` — tools bloqueadas por padrão.

**Padrão de execução — modelo e forma de rodar**

- `model` — qual modelo executa a Skill.
- `effort` — nível de esforço de raciocínio durante a execução.
- `context` — roda a Skill num subagente isolado (uma espécie de _fork_), onde o corpo da Skill vira o prompt do subagente.

> A disponibilidade dessas propriedades opcionais varia conforme a superfície (Claude Code, API, Claude.ai). `name` e `description` são universais.

---

## 3. Progressive Disclosure

Estratégia de revelar informação **em camadas**, carregando só o necessário a cada momento.

### A analogia da livraria

1. Você olha a **capa** e a **contracapa** → faz sentido?
2. Se sim, abre e lê o **índice / introdução** → é mesmo isso?
3. Se sim, vai aos **capítulos específicos** → detalhe completo.

Você nunca leu o livro inteiro para descobrir se ele servia. A Skill funciona igual.

### Por que isso é o coração de tudo

**Escala.** O custo permanente é apenas o Nível 1 (~100 tokens por Skill). Você pode ter dezenas de Skills instaladas sem penalidade de contexto. Níveis 2 e 3 só pesam quando a Skill é de fato usada.

---

## 4. Os três níveis de carregamento

| Nível                           | Conteúdo                                              | Quando carrega                           | Custo                  |
| ------------------------------- | ----------------------------------------------------- | ---------------------------------------- | ---------------------- |
| **Nível 1 — Metadados**         | `name` + `description` do front matter                | Sempre, na inicialização                 | ~100 tokens por Skill  |
| **Nível 2 — Instruções**        | Corpo do `SKILL.md` (passo a passo, formato de saída) | Quando a task casa com a `description`   | < 5k tokens            |
| **Nível 3 — Recursos e código** | `reference/`, `scripts/`, schemas, templates          | Conforme necessário, arquivo por arquivo | Efetivamente ilimitado |

### Detalhe crítico do Nível 3

Quando o Claude executa `scripts/validate.py`, **o código do script nunca entra no contexto** — só a saída dele. Um script de 500 linhas custa o mesmo que o `"Validação aprovada"` que ele imprime.

É por isso que a boa prática é:

- **Corpo curto** (Nível 2) — só o fluxo de decisão.
- **Peso empurrado para `reference/`** (Nível 3) — lido só quando necessário.
- **Dados e análises determinísticas em `scripts/`** (Nível 3) — executados, não lidos.

> Nem toda Skill precisa dos três níveis. Nível 1 é certeza. Algumas param no Nível 2. A maioria das Skills úteis chega ao Nível 3, com pesos diferentes.

O raciocínio em níveis também serve como **método de design**: escreva o Nível 1, depois o Nível 2, depois o Nível 3.

---

## 5. As fases de execução

Mapeamento das fases da anotação da aula sobre a arquitetura oficial.

### FASE 0 — Startup / Indexação

Na inicialização, o Claude varre o sistema de arquivos e injeta o **Nível 1** (name + description) de cada Skill no system prompt. Ele sabe apenas que a Skill existe e para que serve.

### FASE 1 — Roteamento / Decisão

Chega o prompt do usuário. O **modelo** compara o contexto com as `description` indexadas e decide: chamo ou não chamo?

Duas formas de disparo:

- **Slash command** — `/team-code-review` (explícito, determinístico)
- **Contexto** — "quero fazer um code review" → o modelo casa com a Skill (implícito, depende da qualidade da `description`)

### FASE 2 — Carregar o corpo

Decidido o disparo, o Claude lê o `SKILL.md` **via bash** e traz o **Nível 2** para a janela de contexto: os steps, o fluxo, o padrão de saída esperado.

### FASE 3 — Leitura condicional (Nível 3, opcional)

Se o corpo referencia `reference/PADROES.md` ou um schema, o Claude lê esses arquivos — **só os que a task exige**. Precisa apenas do schema de vendas? Só ele é carregado. O resto permanece no disco custando zero tokens.

### FASE 4 — Scripts / Execução (Nível 3, opcional)

Se o corpo menciona um executável, o Claude roda via bash e recebe **apenas a saída**. Aqui entram as operações determinísticas: parsing, validação, cálculo, lint.

### FASE 5 — Execução de fato da tarefa

Com instruções (Nível 2) + contexto adicional (Fase 3) + resultados determinísticos (Fase 4), o Claude entrega a resposta no formato padronizado que a Skill definiu.

---

## 6. Os ciclos possíveis

As Fases 3 e 4 são **condicionais** — daí os três caminhos.

### Ciclo A — Skill simples

```
0 → 1 → 2 → 5
```

O corpo do `SKILL.md` já contém tudo. Nada de referências, nada de scripts.
_Ex.: uma Skill de tom de voz para respostas de suporte._

### Ciclo B — Skill completa

```
0 → 1 → 2 → 3 → 4 → 5
```

Carrega contexto adicional **e** executa scripts. O caminho mais comum em Skills robustas.
_Ex.: `TeamCodeReview` — lê o guia de padrões do time (`reference/`), roda o script de diff/lint (`scripts/`), e só então redige o review._

### Ciclo C — Contexto sem execução

```
0 → 1 → 2 → 3 → 5
```

Precisa de mais contexto, mas nada determinístico a executar.
_Ex.: uma Skill de arquitetura que consulta `reference/ADRs.md` antes de opinar._

> Não existe caminho que pule a Fase 2. E a Fase 4 sem a Fase 3 também é válida (script sem referência) — o diagrama da aula apenas destaca os três cenários mais frequentes.

---

## 7. Exemplo oficial: skill de PDF

Rastreando o exemplo da documentação pelas fases:

| Fase  | O que acontece                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------------------ |
| **0** | System prompt recebe: `PDF Processing — Extract text and tables from PDF files, fill forms, merge documents` |
| **1** | Usuário: _"Extraia o texto deste PDF e resuma-o"_ → casa com a description                                   |
| **2** | `bash: read pdf-skill/SKILL.md` → instruções no contexto                                                     |
| **3** | Claude avalia: preenchimento de formulário não é necessário → **`FORMS.md` não é lido**                      |
| **4** | _(pulada — não há script necessário aqui)_                                                                   |
| **5** | Executa a extração e o resumo                                                                                |

Ciclo resultante: **0 → 1 → 2 → 3 → 5** (a Fase 3 aqui é a decisão _de não ler_).

---

## 8. Checklist de boas práticas

- [ ] `description` diz **o que faz** e **quando usar** — ela é o classificador
- [ ] `name` em minúsculas com hífens, sem "claude"/"anthropic", ≤ 64 chars
- [ ] Corpo do `SKILL.md` curto — abaixo de ~5k tokens
- [ ] Detalhe extenso empurrado para `reference/`
- [ ] Lógica determinística em `scripts/`, não no corpo
- [ ] Referências a arquivos explícitas no corpo (o Claude só lê o que for citado)
- [ ] Padrão de saída definido no corpo
- [ ] `allowed-tools` / `disallowed-tools` configurados se houver risco de segurança
- [ ] Testar o disparo por contexto, não só pelo slash command

---

## 9. Segurança

Skills dão ao Claude **novas capacidades via instruções e código**. Isso as torna poderosas — e arriscadas se vierem de fonte desconhecida.

- **Use apenas Skills de fontes confiáveis**: criadas por você ou pela Anthropic.
- **Audite todos os arquivos**: `SKILL.md`, scripts, imagens, recursos. Procure chamadas de rede inesperadas ou acessos a arquivos fora do escopo declarado.
- **Fontes externas são risco especial**: Skills que buscam dados de URLs podem receber instruções maliciosas no conteúdo retornado.
- **Trate como instalar software.**

---

## 10. Restrições por superfície

|                            | Claude Code                                                  | Claude API              | Claude.ai                   |
| -------------------------- | ------------------------------------------------------------ | ----------------------- | --------------------------- |
| **Rede**                   | Acesso total                                                 | Sem acesso              | Variável (config. do admin) |
| **Instalar pacotes**       | Local (global desencorajado)                                 | Não — só pré-instalados | Depende da config.          |
| **Escopo**                 | Pessoal (`~/.claude/skills/`) ou projeto (`.claude/skills/`) | Todo o workspace        | Individual por usuário      |
| **Skills pré-construídas** | Não (só custom)                                              | Sim                     | Sim                         |

> Skills **não sincronizam entre superfícies**. Uma Skill do Claude Code não aparece na API nem no Claude.ai.
