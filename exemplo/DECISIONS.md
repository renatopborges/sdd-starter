# Registro de Decisões — DiárioFit

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

Formato ADR enxuto: data, decisão, por quê, estado. Decisão superada não se
apaga — muda de estado e aponta para a que a substituiu. O detalhe mora na
SPEC; aqui mora o índice do porquê.

---

**D01 · 02/11/2026 · Dados num único arquivo JSON local, fora do Git**
Os treinos moram em `dados/treinos.json`, na máquina do dono; o repositório
guarda só o código.
*Por quê:* um usuário e poucos milhares de registros não pedem banco; o
arquivo aberto é backup, auditoria e portabilidade de uma vez. Fora do Git
porque dado de uso não é histórico de código.
*Estado:* vigente.

**D02 · 09/11/2026 · Python puro + vanilla, sem framework e sem build**
Servidor com `http.server` e páginas em HTML/CSS/JS puros.
*Por quê:* o app tem três telas; framework custaria instalação, build e
atualização eterna para entregar o mesmo. Encaixe venceu moda.
*Estado:* vigente.

**D03 · 21/11/2026 · Carga só em kg, com uma casa decimal**
A exibição em libras foi removida; toda carga é registrada e mostrada em
kg com uma casa.
*Por quê:* a conversão arredondava na ida e na volta, e a evolução do
exercício "andava" sem treino novo. Uma unidade só, sem conversão, sem
fantasma.
*Estado:* vigente.
