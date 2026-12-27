# sdd-starter — Kit de início de projeto com SDD + camada do agente

Um kit para começar projetos de software com **Spec-Driven Development (SDD)** e
trabalho assistido por agentes de IA, sem depender da memória: o método
mora em arquivos, versionados junto do projeto.

## O que é

SDD é desenvolver a partir de uma **especificação que é a fonte única da verdade**:
antes do código, o projeto declara o que não se negocia (constituição), o que se
quer e por quê (spec), registra por que decidiu o que decidiu (decisões) e lista o
que falta (backlog). Sobre esse conjunto, o **`AGENTS.md`** é a porta de entrada
padrão de qualquer agente de IA: um arquivo só com as instruções de trabalho
(lido nativamente pela maioria das ferramentas) e três ponteiros finos para as
exceções (`CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md`) — muitas
portas, uma só verdade.

O kit tem três camadas:

1. **O manual** (`MANUAL-SDD.md`) — o porquê e o como do método.
2. **Os esqueletos comentados** — os documentos do método, vazios de propósito,
   com placeholders `[ENTRE COLCHETES]` e comentários dizendo o que escrever em
   cada seção.
3. **Um exemplo preenchido** (`exemplo/`) — o mesmo conjunto, preenchido para um
   projeto fictício pequeno, para mostrar a forma sem precisar imaginar.

## Como usar num projeto novo

1. **Use este repositório como template** (no GitHub: *Use this template*) ou
   copie os arquivos para a raiz do repositório novo.
2. **Preencha a `CONSTITUTION.md` primeiro.** São as leis do projeto — poucas,
   inegociáveis, escritas antes de qualquer código. Se você não sabe o que pôr,
   adapte os princípios-modelo que vêm no esqueleto.
3. **Depois a `SPEC.md`.** Objetivo, regras de negócio numeradas, o que está
   fora de escopo e o que ainda está **[A CONFIRMAR]**. Ambiguidade se marca,
   nunca se resolve em silêncio.
4. **Ajuste o `AGENTS.md` (e o nome do projeto nos ponteiros).** Ele amarra
   tudo: ordem obrigatória de leitura, resumo do projeto, como rodar, governança
   com o humano e checklist de entrega. É o arquivo que o próximo agente —
   qualquer agente — lê primeiro.
5. **`DECISIONS.md` e `BACKLOG.md` nascem quase vazios** e crescem com o
   projeto: decisão estrutural tomada entra no registro com o porquê;
   pendência conhecida entra no backlog com origem, critério de validação e situação.
6. **Revise o `.gitignore` e a `LICENSE`.** O `.gitignore` já bloqueia chaves e
   pastas de dados; ajuste ao seu projeto. A licença MIT vale para este kit: o
   código do seu projeto pode ter outra, ou nenhuma.
7. Apague a pasta `exemplo/` quando o projeto ganhar os próprios documentos
   (ou deixe — ela não atrapalha nada além de ocupar a raiz).

## Arquivos

| Arquivo | Papel |
| --- | --- |
| `MANUAL-SDD.md` | O método completo: SDD, documentos essenciais, fluxo de implementação, armadilhas. |
| `AGENTS.md` | Guia único para qualquer agente de IA que trabalhe no projeto (padrão aberto lido nativamente por Codex, Antigravity, Cursor, Windsurf, Copilot no VS Code/CLI, Jules, Cline, Kiro e Zed). |
| `CLAUDE.md` / `GEMINI.md` / `.github/copilot-instructions.md` | Ponteiros finos: importam ou mandam ler o `AGENTS.md` antes de qualquer coisa, cobrindo Claude Code, Gemini CLI e o Copilot em IDEs corporativas (Visual Studio, JetBrains) e na web. |
| `CONSTITUTION.md` | As leis inegociáveis do projeto. Muda raramente, e só por decisão expressa. |
| `SPEC.md` | A especificação viva: objetivo, regras, casos de borda, critérios de aceite, formato, pontos abertos, estado atual. Só o texto vigente: o histórico mora no `HISTORICO.md`. |
| `HISTORICO.md` | Registro não normativo do que mudou em cada versão. Nenhuma regra mora aqui. |
| `design-tokens.css` | Tabela única e normativa dos valores visuais (cores, tipografia, espaçamentos) nos temas claro e escuro, em formato que qualquer agente consome direto. |
| `DECISIONS.md` | Registro ADR enxuto: data, decisão, por quê, estado. |
| `BACKLOG.md` | Pendências conhecidas, cada uma com origem, critério de validação e situação; as concluídas ficam com a data e o pull request. |
| `.gitignore` | O que nunca vai para o Git: chaves, configuração local, dados reais, backups e exportações. |
| `LICENSE` | Licença MIT deste kit. |
| `exemplo/` | Os documentos preenchidos de um projeto fictício (ContaCerta), só para mostrar a forma. |

Plano, tarefas e análise (`specs/<funcionalidade>/`) são opcionais, só para
funcionalidades grandes: o manual explica quando criar, na seção 4.

## Genealogia

O manual nasceu de um curso sobre SDD no Canal Balta no YouTube
([vídeo de abertura](https://www.youtube.com/watch?v=z6Dg0UhcOvo)): o curso foi
transcrito pelo **Sonato** (ferramenta pessoal de transcrição), o texto bruto foi
estruturado pelo **Gemini** num manual de início de projetos, e a prática de três
projetos reais — **Sonato**, **NatoDash** e **Plataforma NatoLearn** — acrescentou
a camada que faltava: o `AGENTS.md` como entrada única para qualquer agente, com
arquivos-ponteiro para as ferramentas que ainda exigem nome próprio. Este kit é
essa experiência destilada em molde: molde de *processo*, que é onde molde ajuda
em vez de limitar.

## Licença

[MIT](LICENSE): use, adapte e distribua à vontade, mantendo o aviso de autoria.
O curso citado acima pertence aos seus autores e não faz parte deste repositório.
