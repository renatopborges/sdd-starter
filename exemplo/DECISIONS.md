# Registro de Decisões — ContaCerta

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

Formato ADR enxuto: data, decisão, por quê, estado. Decisão superada não se
apaga — muda de estado e aponta para a que a substituiu. O detalhe mora na
SPEC; aqui mora o índice do porquê.

---

**D01 · 02/11/2026 · Classificação por regras declaradas, não por aprendizado automático**
Cada lançamento é classificado por regras explícitas do dono (ex.: "se a
descrição contém o nome da quitanda, a categoria é Mercado"), aplicadas por
um motor único. Aprendizado automático que "adivinha" a categoria ficou
fora do escopo.
*Por quê:* regra declarada é auditável — o dono lê a regra e entende por
que cada lançamento caiu onde caiu; uma caixa-preta acertaria talvez mais,
mas ele não conseguiria conferir nem corrigir o critério. Auditabilidade
venceu conveniência.
*Estado:* vigente.

**D02 · 09/11/2026 · Lançamentos em formato aberto (CSV/JSON), sem banco proprietário**
Os lançamentos importados são gravados em arquivos CSV/JSON locais, em
`dados/`, fora do Git; nenhum banco de dados proprietário ou formato
binário fechado.
*Por quê:* o dono abre o arquivo numa planilha e confere com os próprios
olhos; o formato aberto é backup, auditoria e portabilidade de uma vez, e
sobrevive ao app se um dia ele for abandonado.
*Estado:* vigente.

**D03 · 21/11/2026 · Aplicativo local e monousuário, sem login**
O ContaCerta roda só na máquina do dono, serve um usuário e não tem tela
de cadastro nem senha.
*Por quê:* escopo intencional — não há segundo usuário nem acesso remoto
no horizonte; login seria complexidade e superfície de risco protegendo
ninguém. Se um dia houver acesso externo, a decisão volta à mesa antes de
qualquer código.
*Estado:* vigente.
