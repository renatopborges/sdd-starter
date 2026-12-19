# Constituição — ContaCerta

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

As leis deste projeto. Princípio que conflitar com esta constituição não se
executa: questiona-se, decide-se, e só então se altera a constituição.
A SPEC (`SPEC.md`) detalha; aqui mora o que não se negocia.

**1. Classificação só por regras explícitas.**
Todo lançamento é classificado por uma regra declarada, que qualquer pessoa
consegue ler e auditar. Nada de classificar "na mão", lançamento a
lançamento: o que não casar com regra nenhuma aparece como **não
classificado**, à vista, até ganhar regra própria.

**2. Mês fechado não reabre em silêncio.**
Fechar o mês é um ato: a partir dele, os lançamentos do período não mudam.
Reabrir exige motivo registrado e fica no histórico do mês — correção
silenciosa em mês fechado é o defeito mais grave deste projeto.

**3. Dado financeiro real não se versiona nem se publica.**
Extratos e lançamentos reais vivem só na máquina do dono, fora do Git.
Exemplos, testes e qualquer texto público usam exclusivamente valores
fictícios, redondos e declarados como fictícios.

**4. A IA responde só pelo contexto.**
Perguntas sobre o mês são respondidas apenas a partir dos lançamentos e
das regras do próprio dono. Sem contexto suficiente, a IA se abstém —
nunca completa com conhecimento genérico sobre finanças.

**5. A spec é a fonte da verdade.**
Toda mudança de comportamento atualiza a spec na mesma passada, com bump
de versão e registro no histórico — spec defasada é defeito.

**6. Os dados são do dono.**
Lançamentos moram em formato aberto e legível (CSV/JSON), exportáveis a
qualquer momento. O app é uma janela sobre os arquivos — nunca o contrário.
