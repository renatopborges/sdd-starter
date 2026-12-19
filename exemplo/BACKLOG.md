# Backlog — DiárioFit

> **EXEMPLO PREENCHIDO — projeto fictício, só para mostrar a forma.**

Pendências conhecidas, com origem e critério de pronto. Item só sai daqui
quando o critério é verificável como cumprido — não quando "parece pronto".

---

**B01 · Gráfico de evolução por exercício**
Hoje a evolução é uma lista de cargas por data; falta a curva visual por
exercício, que é o que o dono realmente consulta antes de treinar.
*Origem:* pedido dele de 28/11/2026, adiado até o registro estar redondo.
*Pronto quando:* cada exercício tiver sua curva de carga máxima por sessão,
desenhada só com os registros existentes (sem registro, "sem dados" —
Constituição §3).

**B02 · Exportação CSV dos treinos**
O JSON é aberto, mas a planilha do dono é onde ele compara meses; falta
exportar período em CSV.
*Origem:* D01 — o arquivo aberto prometia portabilidade; o CSV é a segunda
metade dela.
*Pronto quando:* exportar um período gerar CSV que abre na planilha dele
com datas, exercícios, séries e cargas conferindo com o JSON, linha a linha.

**B03 · Lembrete de treino esquecido**
Se um dia de treino típico passa sem registro, o app não avisa — e o dono
só percebe no fim da semana.
*Origem:* relato dele de 05/12/2026 (semana inteira sem perceber a falta de
dois registros).
*Pronto quando:* [A CONFIRMAR o canal do aviso — depende da decisão sobre
notificações na SPEC] e o aviso disparar só para dia típico sem registro,
nunca para dia de descanso.
