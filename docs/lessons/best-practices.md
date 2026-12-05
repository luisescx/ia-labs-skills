# Boas Práticas na Criação de Skills

## Os 6 princípios

| #   | Princípio                                | Resumo                                                                                   |
| --- | ---------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1   | **Description é tudo**                   | Específica, com gatilhos concretos e "Do NOT use". Vaga = não dispara ou dispara demais. |
| 2   | **Uma responsabilidade por skill**       | Review, test-gen e scaffold são três skills, não uma.                                    |
| 3   | **Empurre peso para o nível 3**          | Corpo curto e imperativo; checklist e spec longa vão para `references/`.                 |
| 4   | **Script > prosa para o determinístico** | Pipeline sempre igual vira script bundleado — resultado consistente.                     |
| 5   | **Segurança: você roda código alheio**   | Inspecione antes de instalar; restrinja com `allowed-tools`.                             |
| 6   | **Enxuto e versionado**                  | Skills de projeto no git, revisadas em PR. Não acumule.                                  |

---

## 1. Description é tudo

A `description` é o único ponto de contato entre o pedido do usuário e a decisão de carregar (ou não) a skill. Ela precisa de:

- **Gatilhos concretos** — os termos, extensões e verbos que realmente aparecem nos pedidos.
- **Cláusulas de exclusão** (`Do NOT use for...`) — tão importantes quanto os gatilhos positivos.

Uma description vaga tem dois destinos: **não dispara** quando deveria, ou **dispara demais** e atropela skills mais especializadas.

## 2. Uma responsabilidade por skill

Skill = habilidade. Mas cuidado com a armadilha do granular: **o que é "uma responsabilidade" varia por projeto**. O seu granular não é o granular do colega ao lado, nem o do projeto vizinho.

Por isso, antes de escrever qualquer coisa, faça a **triagem mental**: o que de fato é uma responsabilidade aqui? Às vezes uma responsabilidade legítima envolve duas habilidades — e tudo bem. O que não pode é o balaio de gatos.

E quando a responsabilidade cresce, a saída não é inchar a skill: é usar **sub-skills**. Uma skill de revisão de código pode chamar sub-skills com as convenções específicas de cada camada. Geração de teste pode se dividir em unit / integration / e2e. Scaffold pode se dividir por artefato (repository, service, controller, adapter), cada um com suas convenções — e ainda com as convenções do framework acima das suas.

## 3. Empurre peso para o nível 3

O corpo da skill (nível 2) deve ficar **curto e imperativo**: passo a passo, checklist, critérios de aceite. Todo o resto — convenções longas, specs, tabelas de referência — vai para o **nível 3**: `references/` e `scripts/`.

Fluxo prático:

1. Escreva a skill do jeito que você acha que ela deve ser.
2. Teste.
3. Empurre para o nível 3: o que vira referência, vira referência.
4. Verifique se algo pede script local; se sim, aparte.
5. Repita, sempre mirando o menor corpo possível.

> Regra de bolso: enquanto a convenção é pequena, ela pode viver no corpo. Assim que começa a crescer e gerar novos itens a cada iteração, é hora de mover para uma referência e linkar.

## 4. Script > prosa para o determinístico

A pergunta é uma só: **isso precisa ser determinístico?**

Se sim, vira script no bundle. Script garante resultado consistente; prosa em markdown é interpretação. Um pipeline que roda sempre igual não deveria depender de o modelo reinterpretar a instrução a cada execução.

## 5. Segurança: você roda código alheio

Vale tanto para skills que você baixa da internet quanto para scripts de terceiros que você embute na sua própria skill.

- **Inspecione antes de instalar.** Sempre.
- **Restrinja com `allowed-tools`.** Mesmo que exista algo malicioso, a lista de ferramentas permitidas é uma camada extra: só aquilo passa.

## 6. Enxuto e versionado

**Trate suas skills como código.** Skill de projeto vive no git. Mudança entra via PR, revisada como qualquer outro código. Mesma disciplina, mesma consistência. E não acumule skill morta.

---

## Estudo de caso: `dev-helper` (o que NÃO fazer)

Uma skill com a descrição _"ajuda com código, ajuda com revisão, testes e outras coisas do dia a dia"_.

**Problemas:**

- **Descrição abrangente demais** — qualquer pedido de revisar, implementar ou testar dispara.
- **Item coringa** — "outras coisas do dia a dia de dev" é um convite ao falso positivo.
- **Múltiplas responsabilidades** — revisa código, gera teste e gera scaffolding, tudo num lugar só.
- **Sem `Do NOT use`** — nada delimita a fronteira com skills mais especializadas.
- **Faz um monte de coisa e não faz nenhuma muito bem.**

**Teste que você pode rodar agora:** peça ao próprio Claude para auditar sua skill.

> _Vá dentro da skill `dev-helper`. Verifique em quais pedidos do dia a dia essa skill dispararia indevidamente. Me fale o motivo. E ao final exiba uma tabela._

No exemplo da aula, de 12 pedidos analisados, apenas 2 eram de fato do escopo da skill. Debugar erro, refatorar função, escrever mensagem de commit — todos dariam falso positivo. **Use a ferramenta a seu favor no processo de criação.**

## Estudo de caso: `test-generation` (o que fazer)

A mesma ideia, bem estruturada:

- **Descrição desenvolvida**, com gatilhos claros.
- **`allowed-tools` declarado** no front matter.
- **Passo a passo imperativo** no corpo.
- **Script determinístico** para a parte que precisa ser sempre igual.

**Os 3 passos:**

1. **Encontrar o que está sem teste** — script bash faz a busca determinística por `.test` / `.spec`.
2. **Aplicar a convenção do time** — ainda pequena, então vive no corpo. Quando crescer, vira referência linkada.
3. **Gerar o código** — com base no que foi encontrado + convenções.

**Resultado na prática:** testes gerados para `totalCarrinho` (carrinho vazio, itens nulos, soma de preço, soma de quantidades) e `aplicarCupom` (sem alteração, percentual, 100%). Nos casos com banco de dados, mock aplicado automaticamente — buscar, salvar, erro e render. Tudo seguindo **exatamente** a convenção definida na skill.

---

## O contraste

| `dev-helper`                      | `test-generation`                 |
| --------------------------------- | --------------------------------- |
| Descrição vaga, item coringa      | Descrição específica com gatilhos |
| Três responsabilidades misturadas | Uma responsabilidade              |
| Tudo no corpo                     | Script para o determinístico      |
| Sem `allowed-tools`               | `allowed-tools` restrito          |
| Falsos positivos constantes       | Dispara quando deve               |
| Resultado imprevisível            | Resultado alinhado à expectativa  |

Parece simplista à primeira vista. Mas seguir esse passo a passo mental traz, com o tempo, uma facilidade enorme de criação e de exploração das ideias que podem virar skills.
