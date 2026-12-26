# ContaCerta — Guia Único para Agentes de IA (`AGENTS.md`)

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

> **Fonte única da verdade** para qualquer agente de IA (Claude Code,
> Antigravity, Gemini, Copilot ou outro) que trabalhe no **ContaCerta**. Lido
> nativamente pela maioria dos agentes; `CLAUDE.md`, `GEMINI.md` e
> `.github/copilot-instructions.md` apontam para cá.
>
> **Ordem obrigatória de leitura antes de qualquer mudança:**
> 1. Este arquivo (`AGENTS.md`)
> 2. `CONSTITUTION.md` (os 6 princípios inegociáveis)
> 3. `SPEC.md` (especificação viva; comece pelo histórico de versões)
> 4. `DECISIONS.md` (decisões já tomadas — D01–D03)
> 5. `BACKLOG.md` (pendências conhecidas, com critério de validação e situação)

---

## 1. Resumo do projeto e ambiente

- **O que é:** aplicativo **pessoal e local** de controle financeiro:
  importa extratos da conta, classifica cada lançamento por **regras
  declaradas** e consolida o mês por categoria. Um usuário só, sem conta,
  sem nuvem — o dono importa, confere a classificação e fecha o mês. Não é
  consultoria financeira e não pretende ser.
- **Stack:** Python puro (`http.server`) + HTML/CSS/JS vanilla, sem build;
  lançamentos em arquivos abertos locais (CSV/JSON em `dados/`), fora do
  Git.
- **Como rodar:** `python servidor.py` — sobe em `http://127.0.0.1:8791/`.
- **Como testar:** `python testes.py` — cobre o motor de regras de
  classificação e a consolidação mensal usando uma massa de extratos
  fictícios, sem tocar nos dados reais.
- **Onde mora:** repositório privado `exemplo/contacerta`; o dono trabalha
  num clone local e valida no notebook, que é onde ele fecha o mês.
- **Ciclo de trabalho:** agente altera e testa → publica → dono dá Pull,
  roda e confere a consolidação → devolve prints e impressões.

## 2. Protocolo de comunicação e governança (crucial)

- O dono conduz em linguagem de produto; respostas diretas, sem jargão.
- **Ideia em tom de conversa é exploração, não ordem** — discutir e, se ele
  quiser, registrar no backlog; nunca sair implementando.
- Funcionalidade nova: esboço da tela em texto → ajustes dele → construção.
- **Honestidade de testes:** dizer o que foi testado, como, e o que não foi;
  em divergência, o veredito dele na conferência do mês prevalece.
- Decisão dele vira registro na mesma passada: `SPEC.md` com bump e
  histórico; decisão estrutural em `DECISIONS.md`; pendência em `BACKLOG.md`.

## 3. Regras permanentes (resumo — o texto que manda é a Constituição)

1. Classificação só por regras explícitas e declaradas — nunca "na mão",
   lançamento a lançamento.
2. Mês fechado não reabre em silêncio: reabrir é ato registrado, com motivo.
3. Dado financeiro real nunca entra em Git nem em texto público; exemplos
   e testes usam só valores fictícios.
4. A IA responde só pelo contexto dos lançamentos — sem contexto, ela se
   abstém.
5. A spec é a fonte da verdade, atualizada na mesma passada.
6. Os dados são do dono: formato aberto, exportável, nunca presos ao app.

## 4. Pontos sensíveis (não quebrar)

1. **O motor de regras é a única porta de classificação.** Nenhuma tela,
   importação ou atalho classifica lançamento por fora dele: regra nova se
   declara no arquivo de regras, com teste. Classificação manual escondida
   destrói a auditabilidade, que é a razão de existir do app (D01).
2. **O fechamento do mês é uma trava, não um filtro.** Com o mês fechado,
   `dados/` daquele período é somente leitura para o código; qualquer
   reabertura passa pela função própria, que registra data e motivo no
   histórico do mês. Não contorne a trava "só para corrigir um lançamento".

## 5. Padrão de testes e checklist de entrega

1. `python testes.py` verde antes de publicar; regra nova ganha teste novo.
2. `SPEC.md` sincronizada na mesma entrega (bump + histórico); decisão nova
   em `DECISIONS.md`; pendência nova ou fechada em `BACKLOG.md`.
3. Entrega por pull request, aprovado por ele antes de juntar; pendência
   encerrada vai para "Concluídas" com o `PR #n`.
4. Commits em Conventional Commits, um assunto por commit.
4. Entrega transparente: o que mudou, como foi testado, o que não foi, e o
   que falta ele fazer (em geral: Pull e conferir a consolidação do mês).
