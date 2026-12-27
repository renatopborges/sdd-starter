# [NOME DO PROJETO] — Guia Único para Agentes de IA (`AGENTS.md`)

> **Fonte única da verdade** para qualquer agente de IA ([FERRAMENTAS QUE VOCÊ
> USA: Claude Code, Antigravity, Gemini, Codex, Copilot, Cursor ou outro]) que
> trabalhe em **[NOME DO PROJETO]**. Lido nativamente pela maioria dos agentes;
> os ponteiros `CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md`
> apontam para cá.
>
> **Ordem obrigatória de leitura antes de qualquer mudança:**
> 1. Este arquivo (`AGENTS.md`)
> 2. `CONSTITUTION.md` (os princípios inegociáveis do projeto)
> 3. `SPEC.md` (especificação viva: só o texto vigente; o `HISTORICO.md` é
> registro não normativo e não é leitura obrigatória)
> 4. `DECISIONS.md` (decisões já tomadas e escolhas já descartadas)
> 5. `BACKLOG.md` (pendências conhecidas, com critério de validação e situação)
> 6. `specs/<funcionalidade>/` (plano e tarefas), se a funcionalidade em curso
>    tiver pasta própria
> 7. [README TÉCNICO / OUTRO DOCUMENTO, SE HOUVER]

<!-- COMO PREENCHER: este arquivo é esqueleto. Substitua os [PLACEHOLDERS],
     apague os comentários de orientação e mantenha o tom: denso, direto,
     sem burocracia. O AGENTS.md bom é o que um agente que nunca viu o projeto
     lê em 5 minutos e já sabe trabalhar sem quebrar nada. -->

---

## 1. Resumo do projeto e ambiente

- **O que é:** [UMA OU DUAS FRASES: o que o projeto faz, para quem, e o que ele
  deliberadamente NÃO é.]
- **Stack:** [LINGUAGENS, FRAMEWORKS, BANCO, HOSPEDAGEM — só o que está
  decidido; o que não estiver decidido vai para a SPEC como [A CONFIRMAR].]
- **Como rodar:** `[COMANDO]` — sobe em `[URL/PORTA]`. [ATALHOS, SE HOUVER.]
- **Como testar:** `[COMANDO DA SUÍTE]`. [O QUE A SUÍTE COBRE, EM UMA FRASE.]
- **Onde mora:** repositório `[DONO/REPO]` ([público/privado]). [CAMINHO LOCAL
  DE TRABALHO, SE RELEVANTE.]
- **Ciclo de trabalho:** [QUEM ALTERA, QUEM TESTA, QUEM APROVA, COMO A ENTREGA
  CHEGA A QUEM USA. Ex.: agente altera e testa → publica → humano dá Pull,
  roda e valida no aparelho.]

## 2. Protocolo de comunicação e governança (crucial)

<!-- Estas regras são genéricas — funcionaram em projetos reais com agentes.
     Adapte a voz, mas pense duas vezes antes de remover alguma. -->

- **O humano conduz em linguagem de produto/negócio** (foco no *quê*, *porquê*
  e experiência). Respostas diretas e organizadas, sem jargão técnico
  desnecessário — termo inevitável se explica em uma frase.
- **Ideia em tom de conversa é exploração, não ordem.** "Tive uma ideia…",
  "o que acha?" = discutir, dar opinião sincera com motivos e, se o humano
  quiser, **registrar** (proposta/backlog) — nunca sair implementando.
- **Aprovação antes de implementar:** funcionalidade nova segue o ritual
  [DESCREVA O SEU: ex. discutir → mockup/esboço → ajustes → construção].
  Pedido pequeno e inequívoco ("troque o texto X por Y") pode ir direto,
  avisando o que mudou.
- **Pedido estranho se questiona antes de executar:** se algo parece
  contraditório ou capaz de prejudicar o projeto, apresente a consequência
  em uma frase e só siga com a confirmação do humano.
- **Honestidade de testes:** diga sempre o que foi feito, o que foi testado
  (e como) e o que **não** foi testado. Nunca afirme que algo funciona sem
  ter verificado. Em divergência entre auditoria automática e o uso real,
  [DEFINA O ÁRBITRO: ex. o veredito do humano no aparelho prevalece].
- **Decisão do humano vira registro escrito na mesma passada:** comportamento
  muda → `SPEC.md` atualizada com bump de versão, o corpo reescrito para
  o vigente e a mudança registrada no `HISTORICO.md`;
  decisão estrutural → `DECISIONS.md`; pendência nova → `BACKLOG.md`,
  com origem, "validado quando" e situação. Spec defasada é defeito.
- **Entrega por pull request:** toda mudança entra na versão principal
  (`main`) por pull request, nunca direto. O título diz, em linguagem de
  produto, o que mudou para quem usa. O agente abre e só junta depois da
  aprovação do humano.
- **Economia de iterações:** a cota de uso de IA é limitada. Agrupe mudanças
  relacionadas e não faça trabalho que não foi pedido.

## 3. Regras permanentes (resumo — o texto que manda é a Constituição)

<!-- NÃO duplique a CONSTITUTION.md aqui. Liste os princípios em uma linha
     cada, só como índice de bolso; em conflito, vale a constituição. -->

1. [PRINCÍPIO 1 EM UMA LINHA — ex.: a spec é a fonte da verdade.]
2. [PRINCÍPIO 2 EM UMA LINHA]
3. [PRINCÍPIO 3 EM UMA LINHA]
4. […]

## 4. Pontos sensíveis (não quebrar)

<!-- Liste o que já quebrou (ou quase) e o porquê de cada cuidado. Esta seção
     vale ouro: é onde o projeto guarda as cicatrizes para o próximo agente
     não repetir o erro. Comece com os que aparecerem; a seção cresce com o
     projeto. -->

1. **[NOME DO PONTO SENSÍVEL]:** [o que é, por que quebra, o que fazer em vez
   disso.]
2. [EXEMPLO GENÉRICO: "Não remova o trecho X do arquivo Y 'para limpar': ele
   corrige o comportamento Z da biblioteca W; sem ele, os textos somem. Há
   teste cobrindo exatamente isso."]

## 5. Padrão de testes e checklist de entrega

Antes de considerar qualquer mudança pronta, **qualquer agente** deve:

1. **Suíte verde:** rodar `[COMANDO]` e garantir que tudo passa **antes** de
   publicar. Regra ou correção nova ganha caso de teste novo.
2. **Documentação sincronizada na mesma entrega:** `SPEC.md` atualizada
   (bump + corpo no vigente + registro no `HISTORICO.md`) se o
   comportamento mudou; `DECISIONS.md` se houve
   decisão; `BACKLOG.md` se surgiu ou fechou pendência.
3. **Pendência vinculada à entrega:** ao encerrar um item do `BACKLOG.md`,
   mova-o para "Concluídas" com a data e o `PR #n`, no mesmo pull request
   (abra o PR, anote o número e envie a anotação antes de juntar).
4. **Commits em [PADRÃO — ex.: Conventional Commits]**, um assunto por commit.
5. **Entrega transparente:** informar o que mudou, como foi testado, o que
   **não** foi testado e o que falta o humano fazer. O trabalho só está
   "pronto" depois da validação dele.
