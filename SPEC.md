# SPEC — [NOME DO PROJETO]

| Campo | Valor |
| --- | --- |
| Projeto | [NOME E DESCRIÇÃO EM UMA LINHA] |
| Versão da spec | **v0.1 — [RÓTULO DA VERSÃO EM MAIÚSCULAS]** |
| Data | [DD/MM/AAAA] |
| Autor | [QUEM ESCREVEU, A PARTIR DE QUÊ] |
| Estado | [ONDE O PROJETO ESTÁ AGORA, EM UMA OU DUAS FRASES HONESTAS] |

> **Nota de leitura.** Tudo o que não está decidido está marcado **[A CONFIRMAR]**
> e listado na seção de pontos abertos. Nenhuma ambiguidade foi resolvida
> silenciosamente.

<!-- COMO USAR ESTE ESQUELETO: ele replica a estrutura que funcionou em
     projetos reais. Mantenha as seções que servem, remova as que não servem
     e registre a remoção no HISTORICO.md. O que não pode faltar: corpo só
     com o texto vigente, regras numeradas com prefixo, critérios de aceite
     e pontos abertos explícitos. -->

---

> **Histórico:** o registro do que mudou mora no `HISTORICO.md`, arquivo
> **não normativo**. Esta spec contém só o texto vigente: regra que muda
> reescreve o corpo e apaga o texto substituído — nenhuma regra vive em
> nota de versão ou no histórico.

---

## 1. Objetivo e escopo

### 1.1 Objetivo

[O QUE O PROJETO FAZ E PARA QUEM, EM LINGUAGEM DE PRODUTO. Se ninguém consegue
derivar um teste de um requisito, ele não é um requisito — reescreva até ser.]

### 1.2 Dentro do escopo

- [ENTREGÁVEL OU CAPACIDADE 1]
- [ENTREGÁVEL OU CAPACIDADE 2]

### 1.3 Fora do escopo (explícito)

<!-- A seção mais importante para trabalhar com IA: é ela que impede o agente
     de "inventar" funcionalidade plausível que ninguém pediu. -->

- **[O QUE NÃO SERÁ FEITO]** — [motivo em meia frase, se ajudar].

---

## 2. Arquitetura

[AS CAMADAS OU PARTES DO SISTEMA E A NATUREZA DE CADA UMA: o que mora onde,
o que versiona junto, o que fica fora do Git e por quê. Diagrama em texto é
bem-vindo.]

| Camada | O que é | Onde mora |
| --- | --- | --- |
| [CAMADA 1] | [DESCRIÇÃO] | [REPOSITÓRIO / LOCAL / SERVIÇO] |
| [CAMADA 2] | [DESCRIÇÃO] | [REPOSITÓRIO / LOCAL / SERVIÇO] |

---

## 3. Regras de negócio

<!-- Numere tudo: RN-[PREFIXO]-NN, com o prefixo do módulo ou domínio
     desde o primeiro dia (ex.: RN-PESO-01, RN-CT-02). Regra numerada é
     regra que teste, decisão e commit conseguem referenciar — e código
     sem prefixo colide assim que o projeto ganha um segundo módulo. -->

- **RN-[PREFIXO]-01 — [NOME DA REGRA].** [A regra em uma ou duas frases verificáveis.]
- **RN-[PREFIXO]-02 — [NOME DA REGRA].** [EXEMPLO DE REDAÇÃO: "Todo registro exibe a
  data de criação; registro sem data é defeito de importação, não estado
  válido."]

---

## 4. Casos de borda e exceções

<!-- O que acontece quando algo foge do caminho feliz: dado faltando, repetido,
     inválido, serviço fora do ar. Caso não escrito aqui é caso que o agente
     vai decidir sozinho, em silêncio. -->

- **CB-01 — [SITUAÇÃO].** [O que o sistema faz. EXEMPLO DE REDAÇÃO: "Arquivo
  importado duas vezes: nenhum registro é duplicado, e a tela informa quantos
  foram ignorados."]

---

## 5. Critérios de aceite

<!-- Como o humano confere que ficou pronto, no uso real. Cada critério aponta
     para a regra ou o caso de borda que ele verifica. -->

- **CA-01 (RN-[PREFIXO]-01).** [Dado TAL SITUAÇÃO, quando FAÇO ISTO, então VEJO AQUILO.]

---

## 6. Formato e dados

[FORMATOS DE TROCA, SCHEMAS, CONVENÇÕES DE ARQUIVO — o contrato que outras
partes (ou outros agentes) consomem. Mudança aqui costuma ser decisão:
registre em `DECISIONS.md`.]

---

## 7. Pontos abertos — [A CONFIRMAR]

<!-- Toda ambiguidade viva mora aqui, numerada, até ser decidida. Ponto
     decidido sai da lista e a resolução entra no corpo da spec; a mudança
     é registrada no HISTORICO.md. -->

1. **[A CONFIRMAR]** [A PERGUNTA EM ABERTO] — [contexto mínimo para decidir].

---

## 8. Estado atual e pendências

[O RETRATO DO DIA, REESCRITO A CADA ENTREGA RELEVANTE: o que está pronto, o
que está pela metade, o que aguarda decisão e o que o humano precisa fazer.
É esta seção que permite abrir um chat novo só com a leitura obrigatória,
sem resumo manual. Pendências com critério de pronto moram no `BACKLOG.md`;
aqui fica o retrato, lá fica a fila.]
