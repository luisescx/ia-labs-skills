# Anatomia de uma Skill

> Baseado na aula prática com a skill `TeamCodeReview`.

---

## 1. O que é uma Skill na prática

Uma skill é, antes de tudo, **uma pasta com um arquivo de instruções**. Não é código, não é função — é texto estruturado que orienta o modelo.

### Estrutura de pastas

```
.claude/
└── skills/
    └── team-code-review/
        ├── SKILL.md          ← arquivo de instrução (obrigatório)
        ├── scripts/          ← execuções determinísticas
        ├── reference/        ← contexto adicional sob demanda
        └── eval/             ← testes da skill
```

O `SKILL.md` é o coração. Ele se divide em duas partes:

| Parte            | O que é                                             |
| ---------------- | --------------------------------------------------- |
| **Front matter** | Bloco YAML no topo, com propriedades                |
| **Corpo**        | Instruções em Markdown, logo abaixo do front matter |

### Skills executam comandos

Apesar de não serem código, skills **podem executar comandos**. A `TeamCodeReview` usa Bash, mas nada impede Node, Java ou qualquer coisa que rode no terminal e faça sentido no contexto da skill.

---

## 2. Front Matter

Bloco no estilo YAML, **sempre no topo** do `SKILL.md`.

```yaml
---
name: team-code-review
description: Executa code review padronizado em pull requests, verificando padrões de código, cobertura de testes e convenções do time. Use quando o usuário pedir revisão de código, code review ou análise de PR.
allowed-tools: Bash, Read, Grep
disable-model-invocation: false
model: sonnet
---
```

### Os padrões do front matter

O front matter serve para identificar padrões. **A maioria das propriedades é opcional** — mas cada grupo resolve um problema:

**a) Padrão de identidade e disparo** — `name` e `description`
: Os dois únicos **obrigatórios**. Definem quem é a skill e quando ela roda.

**b) Padrão de invocação** — quem/quando pode chamar
: `disable-model-invocation` impede o CLI de carregar a skill sozinha. Com ela ativa, a skill só roda via slash command (`/team-code-review`).

**c) Padrão de ferramenta (foco em segurança)**
: `allowed-tools` — tools que o CLI pode usar **sem pedir permissão**
: `disallowed-tools` — o inverso; tools bloqueadas por padrão

**d) Padrão de execução**
: `model` — qual modelo executa a skill
: `effort` — nível de esforço de raciocínio durante a execução
: `context` — cria um "fork": a skill roda em subagente isolado e o corpo vira o prompt desse subagente

> Todos esses itens dependem do que você quer fazer. O que **sempre** precisa existir: `name` e `description`.

---

## 3. A `description` é um classificador

Este é o ponto mais importante da aula.

A `description` **não é uma descrição simples**. Ela funciona como um **classificador**: é o texto que o modelo lê para decidir se dispara ou não a skill.

### As duas formas de executar uma skill

| Forma             | Como funciona                                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Slash command** | Você digita `/team-code-review` — disparo explícito                                                                     |
| **Contexto**      | Você escreve "quero fazer um code review" e o modelo **interpreta**, encontra a skill que bate com o contexto e dispara |

Na segunda forma, tudo depende da `description`. Se ela estiver mal escrita, o disparo não acontece — ou acontece na hora errada.

> **Detalhe importante:** quem toma a decisão é o **modelo**, não o CLI. O Claude Code apenas dispara. A decisão é do modelo, seja ele qual for.

### Checklist para escrever uma boa description

- [ ] Diz **o que a skill faz**
- [ ] Diz **quando usar** (gatilhos, palavras-chave, situações)
- [ ] Usa os termos que o usuário realmente escreveria
- [ ] Evita ambiguidade com outras skills instaladas

---

## 4. Progressive Disclosure

Estratégia que **revela informação em camadas**, carregando apenas o necessário a cada momento.

### A analogia da livraria

Você quer comprar um livro:

1. **Capa** → primeira leitura, decide se faz sentido
2. **Contracapa / prefácio** → resumo, índice, introdução — ainda faz sentido?
3. **Capítulos específicos** → só agora você lê os detalhes completos

A skill funciona exatamente assim.

### Por que isso é o coração das skills

**Porque dá escala.** Você pode ter dezenas de skills instaladas, porque o custo permanente é apenas o Nível 1. Os níveis 2 e 3 só pesam quando a skill é de fato utilizada.

---

## 5. Os três níveis

```
NÍVEL 1  ─── name + description
             metadados, SEMPRE carregados
             custo permanente, mínimo
                    │
                    ▼  (task casa com a description)
NÍVEL 2  ─── corpo da skill
             instruções, passo a passo
             lido só quando há match
                    │
                    ▼  (o corpo decide que precisa de mais)
NÍVEL 3  ─── reference/ + scripts/
             contexto extra e execução determinística
             carregado sob demanda
```

### Nível 1 — Metadados

`name` + `description`. **Sempre carregados.** É aqui que, a partir do contexto do prompt, se decide: "preciso chamar essa skill ou não?"

### Nível 2 — Corpo

As instruções que devem ser executadas. O passo a passo. **Lido só quando a task casa com a description** — e há um custo de token associado a essa leitura.

### Nível 3 — Reference e Scripts

Após ler o corpo, a skill toma decisões que podem ser:

- **Carregar mais contexto** → pasta `reference/`
- **Executar um comando/script** → pasta `scripts/`

É aqui que a skill realmente ganha contexto e resolve o problema.

> **Nem toda skill passa por todos os níveis.** O Nível 1 é certeza. Algumas param no Nível 2. A maioria chega ao Nível 3 — com pesos diferentes: muita ou pouca informação, depende do caso.

---

## 6. Boas práticas derivadas dos níveis

| Prática                                            | Motivo                                                       |
| -------------------------------------------------- | ------------------------------------------------------------ |
| **Corpo curto**                                    | O Nível 2 é lido inteiro; enxugue                            |
| **Empurre o peso para `reference/`**               | Vira Nível 3, carregado só se necessário                     |
| **Dados e análises determinísticas em `scripts/`** | Precisão maior que instrução em texto                        |
| **Capriche na `description`**                      | A decisão de disparo acontece sobre textos curtos do Nível 1 |

**A precisão de disparo vem daqui:** a decisão acontece sobre os textos curtos do Nível 1. Uma boa description é o que separa um disparo correto de um incorreto.

---

## 7. Progressive Disclosure como método de design

Além de ser um mecanismo de carregamento, o Progressive Disclosure serve como **modelo mental para projetar a skill**:

1. Comece pelo **Nível 1** — defina identidade e gatilho
2. Suba para o **Nível 2** — escreva o corpo, o passo a passo
3. Chegue ao **Nível 3** — externalize referências e scripts

Primeiro isso, depois aquilo. O design segue a mesma progressão do carregamento.
