# Frontmatter de Skills

## 1. O que é o frontmatter

O frontmatter é o bloco de metadados no topo do arquivo `SKILL.md`. Ele descreve a skill para o harness (Claude Code, Codex, Open Code etc.) antes que qualquer conteúdo do corpo seja lido.

Existem dois grupos de parâmetros:

- **Padrão aberto** — interpretados por praticamente qualquer harness.
- **Específicos do Claude Code** — funcionam apenas nesse runner.

O foco deste material está nos parâmetros de padrão aberto, com atenção especial ao `description`.

---

## 2. Parâmetros de padrão aberto

| Parâmetro       | Função                                                                 | Quando usar                                 |
| --------------- | ---------------------------------------------------------------------- | ------------------------------------------- |
| `name`          | Nome da skill. Deve ser igual ao nome da pasta que a contém.           | Sempre                                      |
| `description`   | **Classificador de disparo.** Define se a skill será executada ou não. | Sempre                                      |
| `allowed-tools` | Permite que a skill use tools sem pedir permissão a cada chamada.      | Quando a skill depende de tools específicas |
| `metadata`      | Informações adicionais livres.                                         | Opcional                                    |
| `license`       | Tipo de licença da skill.                                              | Opcional                                    |
| `compatibility` | Pré-requisitos de ambiente (runtime, versão de biblioteca).            | Quando há dependência explícita             |

Exemplo mínimo:

```yaml
---
name: message-commits
description: >
  Generates descriptive commit messages based on staged and unstaged changes.
  Use when the user asks to "create commit message", "commit", or is reviewing
  changes before committing. Do not use for writing code or resolving merge
  conflicts. Produces conventional commit messages (feat, fix, chore, docs).
---
```

---

## 3. O `description` é o item mais importante

O `description` é o **classificador**. É ele que decide, dentro de um pool que pode ter 100 ou 200 skills, qual delas faz sentido disparar naquele momento. Corpo bem escrito com `description` ruim = skill que nunca executa.

### 3.1 Formato recomendado: 4 itens

1. **Quando utilizar** — o contexto de acionamento.
2. **Gatilho** — os termos que acionam, geralmente entre aspas duplas.
3. **Quando NÃO usar** — delimita o escopo e evita disparos indevidos.
4. **O que produz** — o resultado concreto.

---

## 4. Boas práticas de escrita

### 4.1 Sempre escreva em terceira pessoa

O `description` descreve o que a skill **faz**, não conversa com o usuário.

|        | Exemplo                                     |
| ------ | ------------------------------------------- |
| Bom    | Processa arquivos Excel e gera relatório.   |
| Evitar | Posso ajudar a processar arquivos do Excel. |
| Evitar | Você pode usar isso para processar Excel.   |

### 4.2 Seja específico e inclua termos-chave

A mesma lógica dos gatilhos entre aspas, mas aplicada ao texto corrido. Os termos-chave são o que o classificador usa para casar a intenção do usuário com a skill.

|        | Exemplo                                                                                                         |
| ------ | --------------------------------------------------------------------------------------------------------------- |
| Bom    | Gera mensagens de commit no formato conventional commits ("feat", "fix", "docs") a partir de mudanças em stage. |
| Evitar | Ajuda com Git.                                                                                                  |

### 4.3 Evite coisas vagas

Descreva **capacidades e funcionalidades específicas**, não intenções genéricas.

|        | Exemplo                                                       |
| ------ | ------------------------------------------------------------- |
| Bom    | Extrai tabelas de PDFs escaneados via OCR e exporta para CSV. |
| Evitar | Trabalha com documentos.                                      |

> Regra geral: quanto mais específico, mais em terceira pessoa e menos vago, maior a chance de o harness disparar a skill certa no momento certo.

---

## 5. Exemplo prático: skill `message-commits`

**Objetivo:** gerar mensagens de commit a partir das alterações do repositório.

### Frontmatter

```yaml
---
name: message-commits
description: >
  Generates a descriptive commit message based on repository changes.
  Use when creating a commit message, reviewing changes before committing,
  or when the user says "commit", "commit message", or "gerar mensagem de commit".
  Do not use for resolving merge conflicts or writing application code.
  Produces conventional commit messages following the type(scope): subject format.
---
```

### Corpo (`SKILL.md`)

```markdown
## Commit Message Format

Gere a mensagem de commit seguindo o formato abaixo.

### Exemplo 1

- Input: Added user authentication with JWT tokens
- Output: feat(auth): add JWT-based user authentication

### Exemplo 2

- Input: Corrigido erro de null pointer no parser
- Output: fix(parser): handle null input safely

### Exemplo 3

- Input: Atualizada documentação da API
- Output: docs(api): update endpoint documentation
```

---

## 6. Como testar o disparo

O ponto que separa uma skill que funciona de uma que só _parece_ funcionar: **invocar a skill diretamente não testa o `description`**.

Roteiro de teste:

1. **Recarregue as skills** no harness (`/reload skills` no Claude Code).
2. **Invocação direta** — confirma que o corpo da skill funciona.
3. **Invocação por linguagem natural** — é aqui que o `description` é testado de fato.
   - `create commit message for changes` → deve dar load na skill.
   - `gere a mensagem de commit para as alterações do projeto` → deve dar load também.
4. **Verifique o contexto do ambiente.** No exemplo da aula, a skill falhou porque não havia repositório Git inicializado; após `git init` e reabertura do terminal (para o contexto ser recarregado), a execução ocorreu normalmente.
5. **Varie o prompt.** Um prompt pedindo agrupamento por alteração produziu 6 mensagens separadas, enquanto o prompt genérico produziu uma só. A ação executada permanece a mesma — o que muda é o resultado. Isso confirma que a skill é reutilizável.

---

## 7. Checklist rápido

- `name` idêntico ao nome da pasta
- `description` com os 4 itens (quando usar / gatilhos / quando não usar / o que produz)
- `description` em terceira pessoa
- Termos-chave e gatilhos explícitos
- Sem linguagem vaga
- `allowed-tools`, `metadata`, `license`, `compatibility` apenas se necessários
- Corpo com formato e exemplos de input/output
- Disparo testado via linguagem natural, não só invocação direta
