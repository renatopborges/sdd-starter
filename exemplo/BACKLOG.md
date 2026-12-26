# Backlog — ContaCerta

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

Pendências conhecidas, com origem e critério de validação. Item só vai para
**Concluídas** quando o critério é verificável como cumprido — não quando
"parece pronto".

---

**B01 · Importação de CSV de um segundo banco**
Hoje só o extrato do banco principal entra; o da conta secundária é lançado
à mão no fim do mês, o que fere o espírito da Constituição §1.
*Origem:* relato dele no fechamento de novembro/2026 (meia hora de
lançamento manual todo mês).
*Validado quando:* importar o CSV do segundo banco classificar os
lançamentos pelas mesmas regras declaradas, sem duplicar os que já vieram
pelo banco principal, e os testes cobrirem o novo leiaute com massa
fictícia.
*Situação:* em espera — ele enviar um extrato de exemplo do segundo banco

**B02 · Relatório mensal por categoria**
A consolidação existe na tela, mas não sai do app: falta o relatório do
mês por categoria, para guardar junto dos documentos do mês.
*Origem:* fechamento de novembro/2026 — ele montou o resumo numa planilha
à parte, duplicando o que o app já calculava.
*Validado quando:* um clique gerar o relatório do mês fechado em formato
aberto, com totais por categoria conferindo com a consolidação da tela,
centavo a centavo, usando só lançamentos do período.
*Situação:* pronto para o agente

**B03 · Detecção de despesas recorrentes**
Assinaturas e mensalidades aparecem lançamento a lançamento; nada avisa
que uma despesa nova virou recorrente — nem que uma conhecida sumiu.
*Origem:* ele só percebeu uma assinatura duplicada três meses depois,
conferindo o extrato na mão.
*Validado quando:* o fechamento do mês listar as despesas detectadas como
recorrentes (mesma descrição e valor em pelo menos 3 meses seguidos),
sinalizar recorrente esperada que não apareceu, e a detecção rodar só
sobre os lançamentos — sem regra nova escondida fora do motor (D01).
*Situação:* com o dono

---

## Concluídas

Nenhuma até aqui.
