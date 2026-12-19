# Registro de Decisões — [NOME DO PROJETO]

Formato ADR enxuto: data, decisão, por quê, estado. Decisão superada não se
apaga — muda de estado e aponta para a que a substituiu. O detalhe mora na
SPEC; aqui mora o índice do porquê.

<!-- QUANDO REGISTRAR: toda decisão estrutural ou de produto que custaria
     caro reverter, e toda escolha descartada que alguém (humano ou agente)
     poderia propor de novo daqui a seis meses. Se o porquê não couber em
     duas linhas, a decisão provavelmente ainda não está madura. -->

---

**D01 · [DD/MM/AAAA] · [EXEMPLO] Formato de dados em arquivos abertos versionados**
[EXEMPLO FICTÍCIO — SUBSTITUA PELAS SUAS DECISÕES.] Os dados do projeto
circulam como arquivos em formato aberto e legível (ex.: JSON/Markdown),
versionados junto do código, nunca presos a um banco opaco como única cópia.
*Por quê:* arquivo aberto é dado que humano lê, agente audita e qualquer
ferramenta futura importa; banco como única cópia vira cativeiro.
*Estado:* vigente.

**D02 · [DD/MM/AAAA] · [TÍTULO DA DECISÃO]**
[A decisão em uma ou duas frases.]
*Por quê:* [o motivo — inclusive o que foi descartado e por quê].
*Estado:* vigente.
