# 📘 Manual de Implementação: Spec-Driven Development (SDD)

> **Guia prático e estratégico para iniciar projetos de software orientados a especificação com agentes de Inteligência Artificial.**
>
> **Versão 2 (19/12/2026):** inclui a **camada do agente** (seção 4.6) — o arquivo de entrada único para qualquer agente de IA, com arquivos-ponteiro por ferramenta. Acréscimo a partir da prática real dos projetos Sonato, NatoDash e Plataforma NatoLearn.
>
> **Versão 2.1 (19/12/2026):** estrutura de arquivos alinhada à do kit (documentos permanentes na raiz; plano, tarefas e análise opcionais, por funcionalidade), seção 4.7 (`DECISIONS.md` e `BACKLOG.md`) e crédito ao curso de origem.
>
> **Versão 2.2 (26/12/2026):** adoção do padrão aberto **`AGENTS.md`** (no plural) como arquivo central lido nativamente pela maioria dos agentes, importação automática via `@AGENTS.md` em `CLAUDE.md` e `GEMINI.md`, e inclusão de `.github/copilot-instructions.md`.
>
> **Versão 2.3 (26/12/2026):** entrega por **pull request** em todos os projetos, pendência concluída vinculada à entrega e novo formato do `BACKLOG.md`: linha **Situação**, seção **Concluídas** e *"validado quando"* no lugar de *"pronto quando"*, que era lido como prazo (seções 4.7 e 4.8).

---

## 1. Visão Executiva: O que é SDD?

O **Spec-Driven Development (SDD)** — ou *Desenvolvimento Orientado a Especificação* — é um paradigma de engenharia de software no qual **a especificação deixa de ser uma documentação passiva e passa a ser a Fonte Única de Verdade (*Source of Truth*) do sistema**.

No modelo tradicional de desenvolvimento, o código era o artefato durável e a documentação era descartável (e frequentemente desatualizada). Com o avanço dos agentes de IA, o SDD inverte essa lógica:

| Dimensão | Modelo Tradicional | Spec-Driven Development (SDD) |
| :--- | :--- | :--- |
| **Fonte de Verdade** | O código-fonte em produção | A especificação versionada no repositório |
| **Artefato Durável** | Código | Especificação (`SPEC.md` e os demais documentos do método) |
| **Artefato Regenerável** | Documentação | Código-fonte (`src/`) |
| **Resolução de Conflitos** | Ajusta-se a documentação (ou ignora-se) | **A especificação sempre prevalece** |
| **Refatoração / Evolução** | Reescrita manual de código | Atualização da spec + regeneração controlada |

> **Princípio Fundamental:** No SDD, o código é sempre gerado *a partir* da especificação — nunca o contrário. Toda mudança de comportamento ou nova funcionalidade começa na especificação.

### SDD não é Waterfall (Cascata)
Ao contrário do modelo em cascata tradicional — que exigia especificar o sistema inteiro meses antes da primeira linha de código —, o SDD opera em **ciclos curtos, iterativos e por funcionalidade**. A especificação é enxuta, vive no Git (com branches e Pull Requests) e tem baixo custo de alteração. Se alterar uma spec exige modificar dezenas de regras, é sinal de que a funcionalidade está grande demais e precisa ser fatiada.

---

## 2. Por que o SDD é Essencial na Era dos Agentes de IA?

A engenharia de software passou por três ondas rápidas com IA:
1. **Autocomplete (2021–2023):** IA sugerindo linhas e trechos de código.
2. **Chats e Agentes de Arquivo (2024–2025):** IA gerando arquivos completos.
3. **Agentes Autônomos (2025+):** IA estruturando e escrevendo projetos inteiros.

**O gargalo mudou de lugar.** Escrever código deixou de ser o fator limitante. Hoje, os maiores riscos de negócio e engenharia são:
* **Decisões implícitas:** A IA gera código rápido demais, embutindo escolhas técnicas e de negócio não validadas.
* **Crise de revisão:** Revisar centenas de arquivos gerados sem contexto claro é inviável e propenso a falhas silenciosas.
* **Comportamento estocástico:** Pedir a mesma coisa à IA 30 vezes pode gerar 30 implementações distintas — o que inviabiliza times trabalhando em paralelo sem uma base formal.

### Vibe Coding vs. SDD: Quando usar cada um?

O *Vibe Coding* (ciclo informal de *prompt $\rightarrow$ gerar $\rightarrow$ testar $\rightarrow$ novo prompt*) tem seu valor, mas não substitui engenharia em sistemas críticos.

| Critério | Vibe Coding | Spec-Driven Development (SDD) |
| :--- | :--- | :--- |
| **Onde vive o contexto** | Na janela do chat (se perde ao reiniciar) | Versionado no repositório Git |
| **Fluxo de trabalho** | Gerar primeiro, entender depois | Entender primeiro, gerar depois |
| **Revisão humana** | Opcional ou baseada apenas em teste visual | Obrigatória em portões de revisão (*Revision Gates*) |
| **Rastreabilidade** | Nenhuma | Completa: Requisito $\rightarrow$ Tarefa $\rightarrow$ Commit |
| **Custo inicial** | Quase zero | Médio/Alto (exige disciplina de escrita) |
| **Custo de manutenção** | Cresce exponencialmente com o tempo | Estável e previsível no longo prazo |
| **Indicação de uso** | Protótipos, PoCs, scripts pontuais, landing pages, projetos descartáveis | Sistemas de longo prazo, times multidisciplinares, regras de negócio complexas, ambientes com auditoria e compliance |

---

## 3. Os Quatro Pilares do SDD

Para que o método funcione sem perder o controle de negócio ou técnico, toda iniciativa SDD deve respeitar quatro princípios inegociáveis:

1. **Intenção antes de Implementação (*O quê* e *Por quê* antes do *Como*)**
   * Separe claramente o problema de negócio das escolhas tecnológicas.
   * *Erro comum:* Citar frameworks, bancos de dados ou bibliotecas dentro da especificação de negócio.
2. **Especificação Executável e Verificável**
   * A spec não existe apenas para leitura; ela alimenta a geração de código e testes.
   * **Regra de Ouro:** Se ninguém consegue derivar um teste objetivo de um requisito, ele não é um requisito válido.
   * *Exemplo ruim:* "O sistema deve ser rápido."
   * *Exemplo bom:* "A listagem deve responder em até 300 ms sob carga de 10.000 registros."
3. **Contexto Explícito**
   * Elimina o "conhecimento tribal" (regras que vivem apenas na cabeça de um colaborador ou perdidas em conversas de Slack, Teams e WhatsApp). Tudo o que impacta o sistema deve estar escrito nos artefatos do repositório.
4. **Portões de Revisão (*Revision Gates*)**
   * O humano atua como arquiteto, decisor e auditor entre cada fase.
   * *Erro comum:* Aprovar sugestões da IA sem ler (*allow, allow, allow*), transformando o SDD em um *vibe coding* disfarçado.

---

## 4. Documentos Essenciais e suas Finalidades

Os documentos do método se dividem em dois grupos:

* **Permanentes, na raiz do projeto:** existem desde o primeiro dia e valem para o projeto inteiro. São os arquivos que vêm prontos neste kit.
* **Por funcionalidade, em `specs/<funcionalidade>/` (opcionais):** plano, tarefas e análise de uma entrega específica. O kit não traz esqueleto deles; crie quando a funcionalidade pedir.

```text
meu-projeto/
├── AGENTS.md                  # Camada do agente: padrão aberto p/ qualquer IA (ver 4.6)
├── CLAUDE.md                  # Ponteiro fino (@AGENTS.md) -> Claude Code
├── GEMINI.md                  # Ponteiro fino (@AGENTS.md) -> Gemini CLI / Antigravity
├── .github/
│   └── copilot-instructions.md # Ponteiro fino -> GitHub Copilot (Visual Studio, JetBrains, Web…)
├── CONSTITUTION.md            # Passo 0: Leis e guard-rails globais do projeto
├── SPEC.md                    # Passos 1 e 2: O quê e Por quê (especificação viva)
├── DECISIONS.md               # Registro das decisões e dos seus porquês (ver 4.7)
├── BACKLOG.md                 # Pendências com critério de validação (ver 4.7)
├── specs/                     # OPCIONAL: uma pasta por funcionalidade grande
│   └── <funcionalidade>/
│       ├── plan.md            # Passo 3: O Como (Arquitetura e Tecnologia)
│       ├── tasks.md           # Passo 4: Plano de execução ordenado e rastreável
│       └── analysis-report.md # Passo 5: Auditoria de consistência pré-código
└── src/                       # Passo 6: Código-fonte e testes gerados pela IA
```

**Quando criar a pasta da funcionalidade?** Quando ela mexe em várias partes do sistema, muda o modelo de dados ou um contrato, ou não cabe numa única entrega revisável. Abaixo disso, a `SPEC.md` atualizada e a aprovação humana bastam: os passos 3 a 5 acontecem na conversa com o agente, sem virar arquivo. Os portões humanos valem nos dois casos.

> Ferramentas como o GitHub Spec Kit usam outra organização de pastas. Ao adotar uma delas, siga a da ferramenta e ajuste a ordem de leitura no `AGENTS.md`.

### 4.1. `CONSTITUTION.md` — A Constituição (Guard-rails Globais)
* **Viés:** Técnico e Governança Corporativa.
* **Quando é criado:** Uma única vez no início do projeto (atualizado apenas em mudanças estruturais).
* **Finalidade:** Definir as leis inegociáveis que o agente de IA **não pode violar** em nenhuma hipótese. Mais importante do que dizer *o que fazer* é deixar explícito *o que não fazer*.
* **O que deve conter:** Padrões de arquitetura e camadas, política e cobertura mínima de testes, requisitos de segurança (ex.: JWT, policies/claims), tratamento de dados (ex.: datas sempre em UTC), convenções de nomenclatura, padrão de commits/GitFlow e estrutura de pastas.

### 4.2. `SPEC.md` — A Especificação Funcional
* **Viés:** Negócio e Produto. Requisitos, regras e critérios de aceite não citam tecnologia; a seção de arquitetura da `SPEC.md` do kit só registra o retrato do que já foi decidido.
* **Quando é criado:** No início do projeto, e atualizado a cada nova funcionalidade ou mudança de requisito.
* **Finalidade:** Descrever com precisão o problema, o valor de negócio, o comportamento esperado e os limites da entrega.
* **O que deve conter:** Problema e objetivo, personas/usuários, histórias de usuário, Requisitos Funcionais identificados por ID (`RF01`, `RF02`...), regras de negócio (`RN01`...), casos de borda/exceções, **o que está fora de escopo** (crucial para impedir a IA de "inventar" features) e critérios de aceite objetivos (`CA01`...).

### 4.3. `plan.md` — O Plano Técnico
* **Viés:** Engenharia e Arquitetura.
* **Quando é criado:** Em funcionalidades grandes, após a aprovação humana da `SPEC.md` clarificada.
* **Finalidade:** Traduzir os requisitos de negócio em decisões técnicas, sempre subordinadas à `CONSTITUTION.md` (em caso de conflito, a constituição prevalece).
* **O que deve conter:** Stack tecnológica, arquitetura da solução, modelo de dados, contratos de API (payloads, status HTTP), justificativa das decisões técnicas e riscos mapeados.

### 4.4. `tasks.md` — Lista de Tarefas Ordenadas
* **Viés:** Gestão de Execução e Rastreabilidade.
* **Quando é criado:** Após a aprovação do `plan.md`.
* **Finalidade:** Quebrar o plano técnico em unidades de trabalho **pequenas, ordenadas e verificáveis**, evitando que a IA tente implementar tudo de uma vez e perca o controle.
* **O que deve conter:** Tabela ou lista ordenada com ID (`T01`, `T02`...), descrição da tarefa, origem (qual `RF`, `RN` ou item da Constituição ela atende), dependências explícitas e Critério de Conclusão (*Definition of Done*). Pode ser facilmente convertida em *Issues* para humanos ou agentes.

### 4.5. Relatório de Análise (`analysis-report.md`) — Portão de Qualidade
* **Viés:** Auditoria e Compliance Técnico.
* **Quando é criado:** Antes de gerar a primeira linha de código.
* **Finalidade:** Usar a IA (ou revisão manual) para fazer uma **análise cruzada** entre todos os artefatos anteriores, identificando:
  * Violações à `CONSTITUTION.md`;
  * Requisitos da `SPEC.md` que ficaram de fora do `plan.md`;
  * Itens do `plan.md` sem tarefas correspondentes em `tasks.md`;
  * Tarefas "órfãs" ou inventadas sem origem na especificação.

### 4.6. `AGENTS.md` — A Camada do Agente (Entrada Única para Qualquer IA)

* **Viés:** Governança operacional do agente.
* **Quando é criado:** No início do projeto, junto da Constituição — e atualizado sempre que uma regra permanente de trabalho mudar.
* **Finalidade:** Ser a **fonte única da verdade para qualquer agente de IA** que trabalhe no projeto (Codex, Antigravity, Claude Code, Gemini CLI, GitHub Copilot, Cursor, Windsurf ou outro). É o primeiro arquivo que o agente lê — e o que amarra todos os demais.

**O problema que ele resolve:** historicamente cada ferramenta de agente inventou um arquivo próprio (`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursorrules`…). Se as instruções forem escritas em cada um deles, elas **bifurcam e derivam** com o tempo (o mesmo mal que ataca qualquer documentação duplicada). Hoje o mercado convergiu para o padrão aberto **`AGENTS.md`** (no plural), e a solução combina essa porta padrão com apenas três pontes finas para as exceções:

* **`AGENTS.md` (raiz do projeto)** concentra tudo: é o arquivo principal, o único com conteúdo e já é lido **nativamente** pela maioria dos agentes (OpenAI Codex, Antigravity, Cursor, Windsurf/Devin, GitHub Copilot no VS Code/CLI/Cloud Agent, Google Jules, Cline, Kiro, Amp e Zed).
* **Ponteiros finos para as exceções** (`CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md`): três arquivos curtos que apontam para o `AGENTS.md` — cobrindo o Claude Code (que prioriza `CLAUDE.md` e importa o central via `@AGENTS.md`), o Gemini CLI (que procura `GEMINI.md` por padrão e também aceita `@AGENTS.md`) e o GitHub Copilot em IDEs corporativas (Visual Studio, JetBrains, Xcode, Eclipse e GitHub Web, onde o chat lê apenas `.github/copilot-instructions.md`). Muitas portas, **uma só verdade**.
* **Sem dotfiles legados na raiz:** evite criar `.cursorrules`, `.windsurfrules` ou `.clinerules` — além de obsoletos (essas ferramentas já leem `AGENTS.md` nativamente), arquivos legados na raiz atrapalham editores como o Zed, que carrega apenas o primeiro arquivo de regras que encontra na ordem de busca. *(Caso use o Aider, que não carrega nenhum `.md` automaticamente, basta apontar `read: AGENTS.md` no `.aider.conf.yml` local.)*

**O que deve conter:**
1. **Ordem obrigatória de leitura** (ex.: `AGENTS.md` → `CONSTITUTION.md` → `SPEC.md` → `DECISIONS.md` → `BACKLOG.md`/pendências → README técnico);
2. **Resumo do projeto e do ambiente:** o que é, stack, como rodar, como testar, onde ficam código e dados, repositório e ciclo de trabalho;
3. **Protocolo de comunicação e governança com o humano:** linguagem esperada, o que é ideia para discutir × ordem para executar, quando pedir aprovação, como reportar testes (inclusive o que **não** foi testado);
4. **Resumo executivo da Constituição** — apontando para ela, sem duplicar o texto (a Constituição manda; o `AGENTS.md` referencia);
5. **Pontos sensíveis do código:** o que não pode quebrar, com o motivo de cada item;
6. **Checklist de entrega:** testes verdes, documentação atualizada na mesma entrega, padrão de commits e o que o humano precisa fazer em seguida.

**Relação com os demais artefatos:** o `AGENTS.md` não substitui `CONSTITUTION.md`, `SPEC.md` nem o registro de decisões — ele é a **porta de entrada** que obriga o agente a passar por todos eles, na ordem certa, antes de agir. Sem ele, o SDD depende de o humano repetir as instruções a cada sessão; com ele, o projeto se explica sozinho para o próximo agente.

**Exemplo de arquivo-ponteiro (`CLAUDE.md`):**
```markdown
# [NOME DO PROJETO] — Instrução obrigatória (Claude / Claude Code)

@AGENTS.md

Antes de qualquer leitura, resposta de projeto ou alteração neste repositório,
**leia integralmente [`AGENTS.md`](AGENTS.md)** na raiz do projeto.

`AGENTS.md` é a fonte única da verdade: contém o protocolo de comunicação com o
humano, as regras permanentes de trabalho, os pontos sensíveis e a ordem
obrigatória de leitura dos demais documentos.
```

### 4.7. `DECISIONS.md` e `BACKLOG.md` — A Memória do Projeto

* **Viés:** Governança e continuidade.
* **Quando são criados:** No início do projeto, quase vazios; crescem com ele.
* **`DECISIONS.md`:** registra cada decisão estrutural ou de produto com data, porquê, alternativas descartadas e estado. Evita que alguém (humano ou agente) proponha de novo, meses depois, o que já foi descartado.
* **`BACKLOG.md`:** lista as pendências conhecidas, cada uma com origem, um *"validado quando"* verificável e a **situação**: *com o dono*, *pronto para o agente* ou *em espera — motivo*. Pendência sem critério de validação é desejo, não item de backlog. Item concluído não é apagado: vai para a seção **Concluídas**, com a data e o pull request da entrega (ou *sem entrega vinculada*, quando foi decisão ou teste do humano).
* **Para incluir uma pendência por qualquer agente**, com o projeto aberto:

> *Registre no BACKLOG.md deste projeto a pendência: [o que falta]. Inclua a origem, o critério de "validado quando" e a situação: [com o dono / pronto para o agente / em espera]. Só registre, não implemente.*

* **Projetos com o formato antigo:** troque *"Pronto quando"* por *"Validado quando"*, acrescente a **Situação** em cada item e crie a seção **Concluídas**.

### 4.8. Entrega por Pull Request

* **Viés:** Governança e rastreabilidade.
* **Regra:** toda mudança entra na versão principal (`main`) por pull request, com título que diga o que mudou para quem usa. O agente abre; o humano aprova antes de juntar.
* **Por quê:** cada entrega ganha um link único, que mostra em detalhe tudo o que subiu, e a pendência concluída aponta para ele.
* **Exceção:** a primeira carga do repositório, quando ainda não existe versão principal para comparar.

---

## 5. Como Implementar o SDD no Início do Projeto

O fluxo completo do SDD é composto por **7 passos (0 a 6)** com portões de validação humana bem definidos. Os passos 3 a 5 só viram arquivo em funcionalidades grandes (ver seção 4):

```text
[0. Constituição] ──► [1. Especificar (v1)] ──► [2. Clarificar (v2)] ──► 🛑 PORTÃO HUMANO
                                                                                │
[6. Implementar] ◄── 🛑 PORTÃO HUMANO ◄── [5. Analisar] ◄── [4. Tarefas] ◄── [3. Planejar]
        │
        ▼
  (Mudança de requisito? Volte sempre ao Passo 1 — nunca edite o código diretamente!)
```

### Passo a Passo Operacional

1. **Passo 0 — Estabeleça a Constituição:** Crie o `CONSTITUTION.md` com as diretrizes arquiteturais, de segurança, testes e qualidade da equipe.
2. **Passo 0.5 — Crie a Camada do Agente:** Crie o `AGENTS.md` na raiz (resumo do projeto, governança, pontos sensíveis e a ordem obrigatória de leitura) e mantenha os três ponteiros finos (`CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md`) apontando para ele (ver 4.6).
3. **Passo 1 — Escreva a Especificação (v1.0):** Redija o `SPEC.md` focado apenas no problema, regras de negócio, casos de borda e fora de escopo.
4. **Passo 2 — Execute a Clarificação (v2.0):** Peça ao agente de IA para ler a `SPEC.md` e apontar ambiguidades, lacunas ou contradições por meio de perguntas objetivas. Incorpore suas respostas de volta na `SPEC.md`.
   * 🛑 **Portão Humano 1:** Revise e aprove a `SPEC.md` final.
5. **Passo 3 — Gere o Plano Técnico:** Solicite à IA a criação do `specs/<funcionalidade>/plan.md` baseado na `SPEC.md` e restrito pela `CONSTITUTION.md`. Valide arquitetura, contratos e modelo de dados.
6. **Passo 4 — Quebre em Tarefas:** Gere o `specs/<funcionalidade>/tasks.md` com tarefas atômicas, ordenadas e com critérios de conclusão claros.
7. **Passo 5 — Rode a Análise de Consistência:** Peça à IA uma auditoria cruzada entre Constituição, Spec, Plano e Tarefas para eliminar requisitos órfãos ou escopo inventado.
   * 🛑 **Portão Humano 2:** Revise o relatório e aprove o início da codificação.
8. **Passo 6 — Implementação Incremental:** Instrua o agente a executar **uma tarefa por vez** (`T01`, depois `T02`...), validando compilação e testes a cada passo e gerando um commit rastreável por tarefa.
   * 🛑 **Portão Humano 3:** Revise o código gerado e os testes antes de avançar.

### Regras de Ouro para Sustentação (Pós-Entrega)
* **Spec e Código no mesmo Commit:** Se há um commit alterando código de negócio sem alteração na especificação, existe um desvio de processo. Spec desatualizada vira documentação morta.
* **Falhou? Volte ao Artefato:** Se a implementação falhou ou gerou comportamento indesejado, corrija a tarefa ou a especificação — não fique remendando código via prompts soltos.
* **Ferramental:** O método pode ser aplicado apenas com arquivos Markdown e disciplina, ou acelerado por ferramentas dedicadas como **GitHub Spec Kit** (open source), **OpenSpec** ou **Kiro**, integradas a agentes como GitHub Copilot, Claude Code, Cursor ou Gemini CLI. **O método é o mais importante; a ferramenta é apenas o acelerador.**
* **Referência visual — prints ou vídeo:** em projeto com interface, guarde a referência visual de cada tela: prints por seção (incluindo os estados de interação: formulários, modais, vazio, erro) **ou um vídeo de tela** navegando o app — o agente de IA navega no vídeo e extrai os prints sozinho. A precedência é: a `SPEC.md` manda no comportamento; a referência visual e o `design-tokens.css` mandam no visual; divergência entre eles é defeito a reportar, não escolha livre. Renove a referência quando uma tela mudar de estrutura. *Exemplo real (NatoLife, dez/2026): o dono gravou vídeos de tela navegando o app nos temas claro e escuro, e o agente (Muse) extraiu 131 prints, um por seção de cada aba, para a pasta de identidade visual do projeto.*
* **Checagem de consistência periódica:** de tempos em tempos (e sempre antes de uma migração), confira: versões divergentes entre cópias da mesma spec; códigos de regra repetidos; contagens fixas escritas em texto normativo (elas envelhecem — o número que manda é o do dado); `design-tokens.css` contra o app no ar. Divergência encontrada vira item de `BACKLOG.md`, nunca correção silenciosa.

### Armadilhas Comuns a Evitar
* ❌ **Spec vaga:** Especificação genérica gera código genérico (e errado) em velocidade recorde.
* ❌ **Excesso de cerimônia:** Não aplique burocracia excessiva em scripts descartáveis ou tarefas triviais.
* ❌ **Aprovação automática:** Aceitar outputs da IA sem leitura crítica anula os benefícios do SDD.
* ❌ **Spec abandonada:** Alterar o código diretamente em produção sem atualizar a spec quebra a fonte de verdade.

---

## 6. Exemplo Básico Completo: API Geradora de Senhas Fortes

> **Origem:** a ideia do gerador de senhas fortes vem do desafio prático do curso de SDD do canal Balta no YouTube ([vídeo de abertura](https://www.youtube.com/watch?v=z6Dg0UhcOvo)). Os documentos abaixo são a versão deste manual.

Abaixo está um exemplo enxuto e funcional demonstrando como os 4 documentos principais e o prompt de execução se conectam no início de um projeto real.

### 6.1. `CONSTITUTION.md`
```markdown
# Constituição do Projeto

## 1. Stack e Arquitetura
- Runtime: .NET 10 (C#) com Minimal APIs.
- Persistência: SQLite utilizando Entity Framework Core.
- Camadas: Endpoints HTTP NÃO acessam o banco de dados diretamente; toda comunicação ocorre via camada de Serviço.
- Regras de negócio nunca devem residir em HTTP handlers ou endpoints.
- Nenhuma nova dependência/pacote NuGet pode ser adicionada sem justificativa explícita no `plan.md`.

## 2. Qualidade e Testes
- Framework de testes: xUnit.
- Toda regra de negócio deve possuir testes de unidade cobrindo caminho feliz e casos de borda.
- Todo endpoint deve possuir ao menos um teste de integração.
- Erros de validação devem retornar HTTP 400 seguindo o padrão RFC 7807 (Problem Details).
- O projeto deve compilar sem erros ou warnings.

## 3. Convenções
- Datas e horários devem ser sempre armazenados e retornados em UTC.
- Commits devem referenciar o ID da tarefa (ex.: `feat(T02): implementa serviço gerador de senhas`).
```

### 6.2. `SPEC.md`
```markdown
# Especificação: Gerador e Consulta de Senhas Fortes

## 1. Problema e Objetivo
Usuários e sistemas internos precisam gerar senhas fortes padronizadas e recuperá-las temporariamente por meio de um identificador único.

## 2. Requisitos Funcionais (RF)
- **RF01 — Gerar Senha:** O sistema deve gerar uma senha forte aleatória, armazená-la e retornar um identificador único (GUID) associado.
- **RF02 — Consultar Senha:** Dado um identificador único (GUID) válido, o sistema deve retornar a senha correspondente.

## 3. Regras de Negócio (RN)
- **RN01:** A senha gerada deve conter no mínimo 16 caracteres.
- **RN02:** A senha deve conter obrigatoriamente letras maiúsculas, minúsculas, números e caracteres especiais.
- **RN03:** A senha não pode conter espaços em branco.

## 4. Casos de Borda e Exceções
- **CB01:** Ao consultar um GUID inexistente, o sistema deve informar que o registro não foi encontrado.
- **CB02:** Ao consultar com um formato de identificador inválido, o sistema deve retornar erro de validação.

## 5. Fora de Escopo (Não Implementar)
- Autenticação e autorização de usuários.
- Criptografia avançada em repouso ou expiração automática (TTL) de senhas.
- Interface gráfica (Frontend).

## 6. Critérios de Aceite (CA)
- **CA01:** Solicitar a geração retorna um GUID válido e a senha persistida atende integralmente a RN01, RN02 e RN03.
- **CA02:** Consultar o GUID retornado no CA01 devolve exatamente a mesma senha gerada.
- **CA03:** Consultar um GUID não registrado retorna status de não encontrado sem gerar erro interno.
```

### 6.3. `specs/gerador-de-senhas/plan.md`
```markdown
# Plano Técnico: API Geradora de Senhas Fortes

## 1. Arquitetura
Estrutura em camadas conforme `CONSTITUTION.md`:
- `Endpoints/`: Mapeamento das rotas Minimal API (`PasswordEndpoints.cs`).
- `Services/`: Lógica de geração e validação (`PasswordService.cs`).
- `Data/`: Contexto EF Core (`AppDbContext.cs`) e entidade `PasswordRecord`.

## 2. Modelo de Dados (`PasswordRecord`)
- `Id` (Guid, Chave Primária)
- `Value` (string, Obrigatório, mínimo 16 chars)
- `CreatedAtUtc` (DateTime, UTC)

## 3. Contratos de API
- **POST `/api/passwords`**
  - Retorno `201 Created`: `{ "id": "guid", "createdAtUtc": "iso-8601" }`
- **GET `/api/passwords/{id:guid}`**
  - Retorno `200 OK`: `{ "id": "guid", "password": "string", "createdAtUtc": "iso-8601" }`
  - Retorno `404 Not Found`: Problem Details (quando não encontrado)
  - Retorno `400 Bad Request`: Problem Details (quando formato inválido)

## 4. Decisões Técnicas
- Utilizar `System.Security.Cryptography.RandomNumberGenerator` (nativo do .NET) para geração segura sem adicionar pacotes externos.
```

### 6.4. `specs/gerador-de-senhas/tasks.md`
```markdown
# Plano de Tarefas

| ID | Tarefa | Origem | Dependência | Critério de Conclusão (DoD) |
| :--- | :--- | :--- | :--- | :--- |
| **T01** | Inicializar solution .NET 10, projeto Web API, projeto de testes xUnit e configurar EF Core com SQLite (`AppDbContext` e `PasswordRecord`). | Constituição, Plan §1–2 | Nenhuma | Projeto compila sem warnings e migração inicial é aplicada no SQLite. |
| **T02** | Implementar `PasswordService` com lógica de geração atendendo tamanho, caracteres especiais e ausência de espaços. | RF01, RN01, RN02, RN03 | T01 | Testes unitários cobrindo RN01–RN03 passam 100%. |
| **T03** | Implementar endpoint `POST /api/passwords` integrado ao `PasswordService` para persistir e retornar o GUID. | RF01, CA01, Plan §3 | T02 | Teste de integração confirma status `201` e registro salvo no banco. |
| **T04** | Implementar endpoint `GET /api/passwords/{id}` com tratamento `404` e `400` (Problem Details). | RF02, CB01, CB02, CA02, CA03 | T03 | Testes de integração validam retorno `200`, `404` e `400` com Problem Details. |
```

### 6.5. Exemplo de Prompt Controlado para o Agente de IA (Passo 6)
Ao acionar o agente de IA para implementar, **restrinja o escopo a uma única tarefa por vez**:

> *"Leia os arquivos `CONSTITUTION.md`, `SPEC.md`, `specs/gerador-de-senhas/plan.md` e `specs/gerador-de-senhas/tasks.md`. Implemente **exclusivamente a tarefa T02** dentro da pasta `src/`.*
>
> *Regras obrigatórias:*
> *1. Não implemente nenhuma outra tarefa fora da T02.*
> *2. Não altere arquivos fora do escopo necessário para a T02.*
> *3. Respeite integralmente a `CONSTITUTION.md`.*
> *4. Escreva os testes unitários exigidos pelo Critério de Conclusão da T02 e garanta que todos passem sem warnings."*

---

## 7. Checklist Rápido de Prontidão (Início de Projeto)

Antes de liberar o time ou os agentes de IA para codificar em um novo projeto SDD, valide:

- [ ] `CONSTITUTION.md`, `SPEC.md`, `DECISIONS.md` e `BACKLOG.md` estão na raiz e versionados no repositório Git.
- [ ] O `AGENTS.md` existe na raiz com a ordem obrigatória de leitura, acompanhado dos ponteiros finos (`CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md`) apontando para ele.
- [ ] O `AGENTS.md` referencia Constituição, Spec e Decisões sem duplicar o conteúdo deles.
- [ ] A `CONSTITUTION.md` define claramente arquitetura, padrões, segurança e política de testes.
- [ ] Na `SPEC.md`, requisitos e regras não mencionam tecnologia e são testáveis, há critérios de aceite e está listado o que fica **fora de escopo**.
- [ ] O `BACKLOG.md` tem a **Situação** em cada item e a seção **Concluídas**.
- [ ] As entregas entram na versão principal por pull request.
- [ ] A etapa de clarificação foi executada e revisada por um humano.

**Só para funcionalidades com pasta própria em `specs/`:**

- [ ] O `plan.md` respeita integralmente a `CONSTITUTION.md`.
- [ ] As tarefas em `tasks.md` são pequenas, ordenadas, rastreáveis e possuem definição de pronto.
- [ ] A análise cruzada confirmou que não há requisitos órfãos nem tarefas inventadas.