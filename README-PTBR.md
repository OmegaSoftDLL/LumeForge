# LumeForge

Um SaaS multi-inquilino, escrito inteiro em [Lume](https://github.com/OmegaSoftDLL/Lume), cujo produto é **evidência sobre a própria Lume**: ele compila, testa, prova e faz fuzzing de um corpus de programas Lume reais contra cada entrega da linguagem, e diz qual entrega quebrou o quê, qual lacuna fechou, e quão rápida e quão tipada a linguagem está hoje.

> **Regra de ouro:** toda linha do LumeForge é Lume, o banco de dados também: os dados ficam num armazenamento escrito em Lume, e não há servidor de banco de dados. Uma restrição da Lume nunca é contornada: vai para [`docs/04-LUME-GAPS.pt-BR.md`](docs/04-LUME-GAPS.pt-BR.md) com um programa pequeno que a mostra, e o trabalho segue em outro módulo.

**Situação: fases 1 e 12 de 16 prontas; fases 2, 3, 4, 5, 6, 8 e 15 em parte** (casos e projetos inteiros por arquivo, execuções e fila, a API do executor, comparações e vereditos, lacunas com estado por entrega, relatórios assinados que o `lumeforge verify` confere sem o serviço, "cole o erro, receba a lacuna"). Em volta do serviço: tokens de API, trilha de auditoria da equipe, a linha de comando `forge`, MCP para um agente por HTTP e pela entrada padrão, um cliente tipado que o `lume new client` escreve da descrição que o serviço dá, e o cliente de desktop `forgedesk`. O executor `forgerunner` roda `lume check`, `test`, `prove`, `build` e `run` nos arquivos de um caso dentro de uma caixa do `std/confine` (sem rede, sem arquivo fora da própria pasta, com limite de tempo), no Windows e no Linux, e um membro pode pedir ao serviço que um caso que falha seja reduzido às linhas que ainda falham do mesmo jeito (um executor faz; `forgerunner --shrink` faz para um arquivo, no terminal). O que a ferramenta escreveu em cada trabalho pode ser lido. Rodado de verdade: todos os fontes do LumeScada (506 arquivos, `lume check`) deram o mesmo passa ou falha que o comando à mão em 505, e o que difere bateu no limite de tempo do executor. Um time pode ser avisado num endereço https seu quando uma execução termina e quando duas execuções são comparadas (`forge hook ENDEREÇO`; as mensagens vão assinadas, e `lumeforge --send-hooks` as envia ao lado do servidor). Fase 1: inquilinos, login, papéis e projetos, com os dados em arquivos e sem servidor de banco; `lume verify` passa em todos os arquivos). Este repositório traz o plano, os documentos (em inglês, como nos outros projetos da família) e os programas de estudo da linguagem (`study/`).

## Por que este SaaS

| O que falta à Lume | O que o LumeForge entrega |
|---|---|
| Só quem usa acha os defeitos; a entrega chega sem resultado de regressão | Cada entrega roda contra o corpus inteiro (LumeScada, LumeClaw, LumeOS, LumeDesk e o programa de cada lacuna) e é comparada com a anterior |
| As lacunas são acompanhadas à mão num arquivo Markdown | Uma lacuna é um programa mais um "pronto quando"; o LumeForge roda de novo a cada entrega e fecha ou reabre sozinho |
| Não há contagem publicada de `any`, nem de velocidade, nem fuzzing contínuo | Números por entrega: `any` em assinatura pública, tempo de compilação, tamanho do binário, falhas de fuzzing, vetores de criptografia |

Ele vai além do que serviços assim fazem por outras linguagens: um programa que falha é encolhido a poucas linhas e ligado ao commit que o quebrou; programas corretos recebem erros de propósito, para contar o que o compilador aceita calado; o manual é executado como uma lista de afirmações; e todo veredito é assinado e pode ser conferido offline, sem confiar no serviço. As dezoito funções estão em [`docs/01-PRODUCT.md`](docs/01-PRODUCT.md).

E por ser um SaaS de verdade (inquilinos, login, cobrança, API, filas, aplicação no navegador, linha de comando, desktop, contêineres), construí-lo exercita as partes da Lume que os outros projetos não usam: veja [`docs/05-LUME-COVERAGE.md`](docs/05-LUME-COVERAGE.md).

## Por onde começar

1. [`ROADMAP.md`](ROADMAP.md): as fases, o "pronto quando" de cada uma e as perguntas em aberto.
2. [`ARCHITECTURE.md`](ARCHITECTURE.md): os programas e as três fronteiras que não podem cair.
3. [`docs/00-RESEARCH.md`](docs/00-RESEARCH.md): a pesquisa e por que esta ideia foi a escolhida.

Licença: AGPL-3.0.
