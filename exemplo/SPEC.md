# SPEC — ContaCerta

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

| Campo | Valor |
| --- | --- |
| Projeto | ContaCerta — controle financeiro pessoal e local |
| Versão da spec | **v0.3 — FECHAMENTO DO MÊS** |
| Data | 02/12/2026 |
| Autor | Agente de IA, a partir das conversas com o dono |
| Estado | Importação, classificação e fechamento em uso. Novembro/2026 foi o primeiro mês fechado no app. |

> **Nota de leitura.** Tudo o que não está decidido está marcado **[A CONFIRMAR]**
> e listado na seção de pontos abertos. Nenhuma ambiguidade foi resolvida
> silenciosamente.

---

## Histórico de versões

| Versão | Data | Mudança |
| --- | --- | --- |
| v0.1 | 02/11/2026 | Criação da spec: importação e classificação por regras (D01). Nenhum código construído. |
| v0.2 | 09/11/2026 | Lançamentos em CSV/JSON abertos (D02); caso de borda da importação repetida (CB-01). |
| v0.3 | 02/12/2026 | Fechamento e reabertura do mês (RN-04 e RN-05), depois do primeiro fechamento real. |

---

## 1. Objetivo e escopo

### 1.1 Objetivo

Permitir que o dono saiba, no fim de cada mês, quanto gastou por categoria,
entendendo por que cada lançamento caiu onde caiu.

### 1.2 Dentro do escopo

- Importar o extrato da conta principal.
- Classificar lançamentos por regras declaradas pelo dono.
- Consolidar o mês por categoria e fechá-lo.

### 1.3 Fora do escopo (explícito)

- **Classificação por aprendizado automático** — não é auditável (D01).
- **Login e vários usuários** — há um dono só, na máquina dele (D03).
- **Conexão direta com o banco** — o dono baixa o extrato e importa.
- **Conselho financeiro ou de investimento** — o app mostra, não recomenda.

---

## 2. Arquitetura

| Camada | O que é | Onde mora |
| --- | --- | --- |
| Aplicativo | Servidor local e telas | Repositório |
| Regras de classificação | Arquivo legível, uma regra por linha | `dados/`, fora do Git |
| Lançamentos e meses fechados | Arquivos CSV/JSON | `dados/`, fora do Git |
| Massa de teste | Extratos fictícios | Repositório |

---

## 3. Regras de negócio

- **RN-01 — Classificação só por regra.** Todo lançamento classificado aponta
  para a regra que o classificou.
- **RN-02 — Sem regra, fica à vista.** Lançamento que não casa com nenhuma
  regra aparece como **não classificado**, em lista própria.
- **RN-03 — Primeira regra vence.** Se duas regras casam com o mesmo
  lançamento, vale a que vem antes na lista do dono.
- **RN-04 — Mês só fecha completo.** Não é possível fechar um mês com
  lançamento não classificado.
- **RN-05 — Mês fechado não muda.** Reabrir exige motivo escrito; data e motivo
  ficam no histórico do mês.

---

## 4. Casos de borda e exceções

- **CB-01 — Mesmo extrato importado duas vezes.** Nenhum lançamento é
  duplicado, e a tela informa quantos foram ignorados.
- **CB-02 — Extrato com lançamento de mês fechado.** O lançamento não entra; a
  tela mostra quais ficaram de fora e de que mês são.
- **CB-03 — Arquivo que não é um extrato válido.** Nada é importado, e a
  mensagem diz qual linha não pôde ser lida.

---

## 5. Critérios de aceite

- **CA-01 (RN-01, RN-03).** Dado um extrato importado, quando abro um lançamento
  classificado, então vejo qual regra o classificou.
- **CA-02 (RN-02, RN-04).** Dado um mês com um lançamento sem regra, quando
  tento fechar, então o app recusa e mostra esse lançamento.
- **CA-03 (RN-05).** Dado um mês fechado, quando peço para reabrir sem motivo,
  então o app recusa; com motivo, reabre e registra data e texto.
- **CA-04 (CB-01).** Dado um extrato já importado, quando importo de novo, então
  os totais do mês continuam iguais, centavo a centavo.

---

## 6. Formato e dados

Cada lançamento tem data, descrição, valor, conta de origem, categoria e a regra
que o classificou. Valores em reais, com duas casas; gasto é negativo. Mudança
neste formato é decisão e vai para o `DECISIONS.md`.

---

## 7. Pontos abertos — [A CONFIRMAR]

1. **[A CONFIRMAR]** Compra parcelada conta no mês da compra ou no de cada
   parcela? — hoje entra como vem no extrato, parcela a parcela.
2. **[A CONFIRMAR]** Transferência entre contas do próprio dono é gasto? — só
   passa a importar quando o segundo banco entrar (B01).

---

## 8. Estado atual e pendências

- **Pronto e em uso:** importação da conta principal, classificação por regras,
  consolidação e fechamento do mês.
- **Próximo da fila:** importação do segundo banco (B01).
- **Aguardando o dono:** responder aos dois pontos abertos da seção 7.

A fila completa, com critério de pronto, está no `BACKLOG.md`.
