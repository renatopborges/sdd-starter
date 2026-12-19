# Constituição — DiárioFit

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

As leis deste projeto. Princípio que conflitar com esta constituição não se
executa: questiona-se, decide-se, e só então se altera a constituição.
A SPEC (`SPEC.md`) detalha; aqui mora o que não se negocia.

**1. Os dados são do dono.**
Todos os treinos vivem num único arquivo aberto e legível, exportável a
qualquer momento. O app é uma janela sobre o arquivo — nunca o contrário.

**2. Registrar é mais importante que analisar.**
Nenhuma tela, gráfico ou recurso novo pode piorar o registro: lançar um
treino completo leva no máximo 3 toques a partir da tela inicial.

**3. Número sem registro não existe.**
Sem dado, a interface mostra "sem dados". Nada de estimativa, interpolação
ou média inventada para a tela não ficar vazia.

**4. A spec é a fonte da verdade.**
Toda mudança de comportamento atualiza a spec na mesma passada, com bump
de versão e registro no histórico — spec defasada é defeito.

**5. Segredo não se versiona.**
Nenhuma credencial, token ou chave em arquivo do repositório — nem hoje,
que não há nenhuma, nem quando houver integração externa.

**6. Offline é o estado normal.**
O app funciona inteiro sem rede. Qualquer recurso que dependa de internet
precisa nascer como opcional e degradar sem quebrar o registro.
