# Engenharia de `description` de Skills

## 1. A ideia central

A `description` de uma skill **não é documentação**. É um **classificador**: o único texto que a LLM lê para decidir se a skill dispara ou não naquele pedido do usuário.

Como qualquer classificador, ela pode ser **construída** com um processo repetível e **avaliada** com números — em vez de ser escrita "no feeling" e ajustada por opinião.

Este material apresenta dois prompts auxiliares que automatizam esse ciclo:

| Prompt                        | Função                                                                            |
| ----------------------------- | --------------------------------------------------------------------------------- |
| **Gerador de description**    | Transforma "o que a skill faz / produz" em uma description no formato de 4 partes |
| **Otimizador de description** | Mede a description atual, reestrutura mirando os erros e devolve a vencedora      |

> **Importante:** esses prompts são _ferramentas de apoio_, não obrigatórios. Você pode pedir diretamente à LLM que leia a skill e gere a descrição. O valor do prompt está em **padronizar a triagem mental** — garantir que a decisão siga sempre o mesmo critério, e não o humor do dia.

---

## 2. Prompt 1 — Gerador de description

### 2.1 O prompt

```markdown
Você escreve a `description` de uma skill — é um CLASSIFICADOR que decide se a
skill dispara, não documentação.

Entrada:

- O que a skill faz:
  <preencher>
- O que ela produz:
  <preencher>

Gere a description na fórmula de 4 partes, em frase corrida (folded scalar),
≤ 1536 caracteres:

1. Quando usar
2. Gatilhos concretos entre aspas — 4 a 6 frases que um usuário REALMENTE
   digitaria
3. Quando NÃO usar → cite a skill vizinha pelo nome
4. O que produz

Regras: verbos de ação; nada de "helps with"/marketing; não repita o nome da
skill; gatilhos realistas. Devolva só o bloco YAML da description.
```

### 2.2 A fórmula de 4 partes

| Parte                     | Papel no classificador                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| **1. Quando usar**        | Define a região positiva do espaço de decisão                                            |
| **2. Gatilhos concretos** | Ancoram o classificador na linguagem real do usuário, não na linguagem do autor da skill |
| **3. Quando NÃO usar**    | Desenha a **fronteira** — é o que evita colisão com skills vizinhas                      |
| **4. O que produz**       | Confirma a decisão pelo _output esperado_, não só pelo tema                              |

A parte 3 é a mais negligenciada e a que mais elimina falso-positivo. Citar a skill vizinha **pelo nome** é o que dá à LLM um lugar concreto para redirecionar.

### 2.3 Regras de escrita

- **Verbos de ação** — "gera", "analisa", "converte". Não "auxilia com", "ajuda a".
- **Zero marketing** — "poderosa", "completa", "inteligente" não carregam sinal de classificação.
- **Não repetir o nome da skill** — ele já está no campo `name`; repetir gasta caracteres sem ganho.
- **Gatilhos realistas** — frases que alguém digitaria de fato, incluindo variações informais.
- **Folded scalar, ≤ 1536 caracteres** — frase corrida, sem listas dentro do YAML.

### 2.4 Fluxo prático (o do vídeo)

```
1. Peça à LLM:  "Leia a skill <nome> e me responda o que ela FAZ e o que PRODUZ"
2. Copie as duas respostas para dentro do prompt gerador
3. Rode o prompt  →  recebe a description em formato de 4 partes
4. Peça:  "Aplique essa description na skill <nome>, traduzindo para inglês"
```

O passo 4 é o padrão **pensar em PT-BR, entregar em EN**: você raciocina no idioma em que é mais preciso, e a skill fica no idioma em que é consumida. A tradução é o último passo, nunca o primeiro.

### 2.5 Exemplo preenchido — skill `message-commit`

**Entrada:**

> **O que faz:** gera uma mensagem de commit descritiva analisando o `git diff`. Acionada quando o usuário pede ajuda para escrever mensagens de commit, revisar mensagens de commit ou revisar mudanças no stage.
>
> **O que produz:** mensagem no formato Conventional Commits — `tipo(escopo): descrição`.
>
> | Entrada informal                              | Saída                                                      |
> | --------------------------------------------- | ---------------------------------------------------------- |
> | Added user authentication with JWT tokens     | `feat(auth): add JWT token-based user authentication`      |
> | Fixed bug in payment processing               | `fix(payment): resolve bug in payment processing`          |
> | Updated README with installation instructions | `docs(readme): update installation instructions in README` |

---

## 3. Prompt 2 — Otimizador de description

### 3.1 O prompt

```markdown
Objetivo: melhorar uma description MEDINDO, não opinando.

PASSO 1 — Conjunto de teste (monte uma vez):

- 8 pedidos que DEVEM disparar (positivos, fraseados de formas variadas)
- 8 que NÃO devem: 4 da skill vizinha, 2 "quase-mas-não", 2 triviais
  Separe 60% para treino e 40% para teste (held-out).

PASSO 2 — Pontue a description ATUAL no conjunto de TREINO:
para cada pedido, decida SÓ pela description se a skill dispararia (SIM/NÃO).
Compare com o gabarito. Liste os ERROS: falso-positivo (disparou e não devia)
e falso-negativo (não disparou e devia).

PASSO 3 — Reestruture mirando os erros:

- falso-negativo → adicione gatilho / clareza no "quando usar"
- falso-positivo → aperte a fronteira / reforce o "NÃO use"
  Mude só o necessário.

PASSO 4 — Repontue a nova versão nos MESMOS itens de treino.
Subiu → adota. Não subiu → descarta e tenta outro ajuste.
Repita até 3 iterações sem ganho, ou acerto total.

PASSO 5 — Só no fim, pontue a melhor versão no conjunto de TESTE (held-out).
Esse é o número honesto — evita "decorar" os 16 do treino.

Devolva: tabela iteração × score, a melhor description, e os casos ainda
errados no teste.
```

### 3.2 Por que a composição do dataset é assim

O conjunto de 16 itens não é arbitrário — cada bloco testa uma falha diferente:

| Bloco                  | Qtd | O que expõe                                                                   |
| ---------------------- | --- | ----------------------------------------------------------------------------- |
| **Positivos variados** | 8   | Falso-negativo por vocabulário: a description só reconhece a frase "canônica" |
| **Da skill vizinha**   | 4   | Colisão de fronteira — o erro mais comum e mais caro                          |
| **"Quase-mas-não"**    | 2   | Casos-limite: mesmo domínio, intenção diferente                               |
| **Triviais**           | 2   | Disparo indevido em pedidos genéricos ("oi", "me ajuda")                      |

Sem os 8 negativos, uma description do tipo "use sempre que envolver git" tira nota máxima — e na prática atropela todas as skills vizinhas.

### 3.3 Por que separar treino e teste

Ao iterar sobre os mesmos itens, você acaba ajustando a description **àqueles 16 casos específicos** em vez de ao problema real — o equivalente a decorar o gabarito. O conjunto held-out (40%) nunca é usado durante a otimização; ele só aparece no Passo 5.

**O número que vale é o do teste.** O do treino é otimista por construção.

### 3.4 A regra de ouro do Passo 3

> **Mude só o necessário.**

Cada erro tem um remédio específico, e um só:

| Erro               | Diagnóstico                                | Correção                                     |
| ------------------ | ------------------------------------------ | -------------------------------------------- |
| **Falso-negativo** | A description não cobre uma forma de pedir | Adicionar gatilho ou clarear o "quando usar" |
| **Falso-positivo** | A fronteira está frouxa                    | Apertar o "NÃO use" / nomear a skill vizinha |

Reescrever a description inteira a cada rodada destrói a medição: você não sabe mais **qual** mudança causou o ganho ou a perda.

### 3.5 Critério de parada

- **3 iterações sem ganho** → o teto daquela abordagem foi atingido; o problema provavelmente é de _escopo da skill_, não de redação.
- **Acerto total no treino** → pare e vá para o held-out.

### 3.6 O que a saída revela

No exemplo da aula, o otimizador **removeu um trecho** e **acrescentou outro** — não reescreveu tudo. Esse é o comportamento correto:

> "Tem coisas boas, mas podemos melhorar retirando este pedaço e adicionando este."

Comparar o estado inicial com o final (via `git diff`) torna visível exatamente qual fronteira estava frouxa. Se ainda não há commits, compare manualmente com a versão anterior — o objetivo é ver **o delta**, não só o resultado.

---

## 4. Ciclo completo

```
[Skill existente]
        │
        ▼
"O que FAZ / O que PRODUZ"  ──►  PROMPT GERADOR  ──►  description v1 (4 partes)
                                                              │
                                                              ▼
                                                      Aplicar na skill (EN)
                                                              │
                                                              ▼
                                                     PROMPT OTIMIZADOR
                                                              │
                                        ┌─────────────────────┴──────────────┐
                                        ▼                                    ▼
                              dataset 16 itens                    scoring / reestrutura
                              (60% treino / 40% teste)                       │
                                                                             ▼
                                                              score held-out + vencedora
                                                                             │
                                                                             ▼
                                                                   git diff → revisão
```

---

## 5. Pontos de atenção

1. **Estes prompts são andaimes, não muletas.** A LLM pode gerar os próprios prompts. O que ela não gera por você é a **triagem mental** — a decisão sobre qual skill deve existir, onde ficam as fronteiras e o que é escopo demais.

2. **Você não é obrigado a usar os prompts.** Pedir direto ("leia a skill e melhore a description") funciona. O prompt estruturado só garante consistência entre skills e entre sessões.

3. **PT-BR para raciocinar, EN para entregar.** Aplique a tradução no fim, quando o conteúdo já está resolvido.

4. **Score de treino não é resultado.** Só o held-out conta.

5. **Description de 4 partes não é burocracia.** Cada parte corresponde a um tipo de erro de classificação que ela previne.

---

## 6. Checklist rápido

- [ ] Description tem as 4 partes (quando usar / gatilhos / quando NÃO usar / o que produz)
- [ ] 4 a 6 gatilhos entre aspas, com fraseados realistas e variados
- [ ] Skill vizinha citada **pelo nome** na parte "NÃO use"
- [ ] Verbos de ação; sem "helps with" e sem marketing
- [ ] Nome da skill não repetido no texto
- [ ] Folded scalar, ≤ 1536 caracteres
- [ ] Dataset de 16 itens montado (8 positivos / 4 vizinha / 2 quase / 2 triviais)
- [ ] Split 60/40 feito **antes** de qualquer iteração
- [ ] Score final medido no held-out, não no treino
- [ ] `git diff` revisado para ver exatamente o que mudou
