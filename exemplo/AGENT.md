# DiárioFit — Guia Único para Agentes de IA (`AGENT.md`)

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

> **Fonte única da verdade** para qualquer agente de IA (Claude Code,
> Antigravity, Gemini ou outro) que trabalhe no **DiárioFit**. Os arquivos
> `CLAUDE.md` e `GEMINI.md` apontam para cá.
>
> **Ordem obrigatória de leitura antes de qualquer mudança:**
> 1. Este arquivo (`AGENT.md`)
> 2. `CONSTITUTION.md` (os 6 princípios inegociáveis)
> 3. `SPEC.md` (especificação viva; comece pelo histórico de versões)
> 4. `DECISIONS.md` (decisões já tomadas — D01–D03)
> 5. `BACKLOG.md` (pendências conhecidas, com critério de pronto)

---

## 1. Resumo do projeto e ambiente

- **O que é:** aplicativo **pessoal e local** para registrar treinos de
  musculação (exercício, séries, carga) e ver a evolução por exercício. Um
  usuário só, sem conta, sem nuvem — o dono abre, registra em segundos e
  fecha. Não é rede social de treino e não pretende ser.
- **Stack:** Python puro (`http.server`) + HTML/CSS/JS vanilla, sem build;
  dados em um único arquivo JSON local (`dados/treinos.json`), fora do Git.
- **Como rodar:** `python servidor.py` — sobe em `http://127.0.0.1:8790/`.
- **Como testar:** `python testes.py` — cobre as regras de cálculo de volume
  e a leitura/escrita do JSON, sem tocar nos dados reais.
- **Onde mora:** repositório privado `exemplo/diariofit`; o dono trabalha
  num clone local e valida no celular (é onde ele registra, na academia).
- **Ciclo de trabalho:** agente altera e testa → publica → dono dá Pull,
  roda e valida no celular → devolve prints e impressões.

## 2. Protocolo de comunicação e governança (crucial)

- O dono conduz em linguagem de produto; respostas diretas, sem jargão.
- **Ideia em tom de conversa é exploração, não ordem** — discutir e, se ele
  quiser, registrar no backlog; nunca sair implementando.
- Funcionalidade nova: esboço da tela em texto → ajustes dele → construção.
- **Honestidade de testes:** dizer o que foi testado, como, e o que não foi;
  em divergência, o veredito dele no celular prevalece.
- Decisão dele vira registro na mesma passada: `SPEC.md` com bump e
  histórico; decisão estrutural em `DECISIONS.md`; pendência em `BACKLOG.md`.

## 3. Regras permanentes (resumo — o texto que manda é a Constituição)

1. Os dados são do dono: um arquivo aberto, exportável, nunca preso ao app.
2. Registrar um treino leva no máximo 3 toques a partir da tela inicial.
3. Nenhum número exibido é inventado: sem registro, mostra "sem dados".
4. A spec é a fonte da verdade, atualizada na mesma passada.
5. Segredo não se versiona (hoje não há nenhum — e continuará não havendo
   credencial em arquivo do repositório).
6. Funciona offline, sempre: rede é bônus, nunca requisito.

## 4. Pontos sensíveis (não quebrar)

1. **`dados/treinos.json` é a única cópia dos treinos.** Testes usam arquivo
   temporário próprio; nenhum script de desenvolvimento lê ou escreve no
   arquivo real. Antes de qualquer migração de formato, cópia de segurança
   com data no nome.
2. **Carga é sempre em kg, com uma casa decimal.** A conversão lb→kg foi
   removida na v0.3 porque arredondava duas vezes e a evolução "andava"
   sozinha; não reintroduza sem decisão registrada.

## 5. Padrão de testes e checklist de entrega

1. `python testes.py` verde antes de publicar; regra nova ganha teste novo.
2. `SPEC.md` sincronizada na mesma entrega (bump + histórico); decisão nova
   em `DECISIONS.md`; pendência nova ou fechada em `BACKLOG.md`.
3. Commits em Conventional Commits, um assunto por commit.
4. Entrega transparente: o que mudou, como foi testado, o que não foi, e o
   que falta ele fazer (em geral: Pull e validar no celular).
