# Backlog — [NOME DO PROJETO]

Pendências conhecidas, com origem e critério de validação. Item só vai para
**Concluídas** quando o critério é verificável como cumprido — não quando
"parece pronto".

<!-- COMO USAR: toda pendência que você descobrir e não for resolver agora
     entra aqui, com a origem (de onde ela veio), o validado-quando (como se
     verifica que acabou) e a situação (com quem ela está). Pendência sem
     critério de validação é desejo, não item de backlog. Os itens abaixo são
     EXEMPLOS FICTÍCIOS de forma — apague-os ao criar os seus.

     SITUAÇÃO aceita três valores, escritos assim:
       com o dono              → depende de decisão ou teste do humano
       pronto para o agente    → pode ser executada
       em espera — [motivo]    → parada, com o que está esperando

     A ORDEM no arquivo é a ordem de prioridade. O código (B01…) nunca é
     reutilizado.

     AO CONCLUIR, mova o item inteiro para "Concluídas", troque a linha da
     situação por "Concluída em" com a data e a entrega (PR #n, ou "sem
     entrega vinculada" para decisões e testes do humano).

     PARA PEDIR A UM AGENTE: "Registre no BACKLOG.md deste projeto a
     pendência: [o que falta]. Inclua a origem, o critério de "validado
     quando" e a situação: [com o dono / pronto para o agente / em espera].
     Só registre, não implemente." -->

---

**B01 · [EXEMPLO] Bateria de testes versionada no repositório**
[EXEMPLO FICTÍCIO.] Os scripts de teste vivem fora do repositório; se a
máquina trocar, a suíte se perde e precisa ser reconstruída.
*Origem:* [EXEMPLO: descoberto ao publicar uma correção — os testes
rodaram, mas ninguém sabia onde os scripts estavam.]
*Validado quando:* os scripts estiverem versionados em pasta do projeto e a
bateria rodar verde a partir de um clone limpo, com o comando documentado.
*Situação:* pronto para o agente

**B02 · [EXEMPLO] [TÍTULO DA PENDÊNCIA]**
[A pendência em uma ou duas frases: o que falta e o estado atual.]
*Origem:* [de onde ela veio — decisão, relatório, teste do humano, data].
*Validado quando:* [critério verificável de encerramento].
*Situação:* [com o dono / pronto para o agente / em espera — motivo]

---

## Concluídas

**B00 · [EXEMPLO] README do projeto na raiz**
[EXEMPLO FICTÍCIO.] A raiz ainda tinha o README genérico do GitHub.
*Origem:* [EXEMPLO: publicação inicial.]
*Validado quando:* a raiz tiver um README que diga o que é e como roda.
*Concluída em:* [DD/MM/AAAA] · PR #[n]
