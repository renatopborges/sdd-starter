# Constituição — [NOME DO PROJETO]

As leis deste projeto. Princípio que conflitar com esta constituição não se
executa: questiona-se, decide-se, e só então se altera a constituição.
A SPEC (`SPEC.md`) detalha; aqui mora o que não se negocia.

<!-- COMO ESCREVER A SUA: poucos princípios (5 a 13), cada um com título-lei
     em negrito e uma ou duas linhas de porquê. Princípio bom é o que um agente
     consegue verificar sozinho ("isto viola o princípio 3?"). Os quatro
     primeiros abaixo são MODELOS genéricos, escritos como exemplo de redação
     a partir do que funcionou em projetos reais — adapte, substitua ou apague
     os que não forem leis do seu projeto, e acrescente os seus nos espaços
     seguintes. -->

**1. A especificação é a fonte da verdade.** [EXEMPLO — ADAPTAR]
Toda mudança de comportamento atualiza a spec na mesma passada, com bump de
versão e registro no histórico — spec defasada é defeito, não detalhe.

**2. Segredo não se transcreve nem se versiona.** [EXEMPLO — ADAPTAR]
Chave, token ou senha nunca aparece em arquivo do repositório, log ou
documento — nem como exemplo. Valor com cara de segredo é mascarado sempre;
credencial mora em [VARIÁVEL DE AMBIENTE / COFRE / CONFIGURAÇÃO LOCAL FORA DO GIT].

**3. Nada se decide em silêncio.** [EXEMPLO — ADAPTAR]
Ambiguidade se marca **[A CONFIRMAR]** e se lista na spec; divergência com a
fonte se transpõe como está e se declara — corrigir é decisão registrada,
nunca ajuste silencioso de quem executa.

**4. Verifica-se antes de afirmar.** [EXEMPLO — ADAPTAR]
Conclusão se testa contra os dados vivos e no uso real antes de ser dita
como fato. "Deveria funcionar" não é verificação.

**5. [SEU PRINCÍPIO]**
[O porquê em uma ou duas linhas.]

**6. [SEU PRINCÍPIO]**
[O porquê em uma ou duas linhas.]

<!-- Acrescente quantos forem necessários — e resista a acrescentar os que
     não forem. Constituição inchada vira decoração: ninguém lê, ninguém
     cobra. Se um princípio nunca foi invocado para barrar nada, ele
     provavelmente é preferência, não lei — e preferência mora na SPEC. -->
