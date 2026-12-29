# 04 — Restrições da Lume encontradas pelo LumeForge

Para os desenvolvedores da Lume. Cada item traz um programa pequeno que mostra o defeito, o que esperávamos, o que aconteceu, e "pronto quando". Duas regras de ouro do dono (27/12/2026):

1. **Nada entra neste documento sem issue no GitHub.** Cada pendência, dívida ou pedido tem a sua, com o rótulo `lume-toolchain`, e o número fica ao lado do item.
2. **Um problema da linguagem nunca é contornado**, nem com outra linguagem nem com um desvio em Lume. O que depende dele para, com o número da issue, e o trabalho segue em outra parte até a solução vir dos desenvolvedores da Lume.

Entrega instalada: `lume 1.3.0`, `2026.52.8 (8044764f)`; o estudo começou na `2026.52 (2187f5d9)`.

## O que mais pesa hoje, em ordem (28/12/2026, entrega 2026.52.8)

Os pontos fracos que sobraram depois de construir o LumeForge até aqui. Cada um tem item e issue; a ordem é a de quanto custam a quem escreve um serviço em Lume.

| # | Ponto fraco | O que custa | Item | Issue |
|:-:|---|---|:-:|---|
| 1 | Um nome de tipo que ninguém declarou é aceito em silêncio | Uma letra trocada desliga a conferência da função, e nada avisa | 22 | [#35](https://github.com/OmegaSoftDLL/LumeForge/issues/35) |
| 2 | Não dá para exigir tipo em tudo: o cliente gerado é recusado e a biblioteca não dá nome aos seus valores | Na biblioteca, 1.784 das 2.363 funções oferecidas (75%) têm parâmetro sem tipo: `sha256(5)` e `csv_parse(5)` passam no `lume check` e param em execução. `typed = "public"` existe desde a 2026.52.6 (issue #2) e continua desligado: 99 parâmetros sem tipo no LumeForge, 36 do cliente gerado e 63 com valores da biblioteca | 21 | [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34) |
| 3 | Erro de tipo apontado no lugar errado | Quem corrige abre um arquivo da instalação ou uma declaração que está certa; uma segunda chamada errada nem aparece | 23 | [#36](https://github.com/OmegaSoftDLL/LumeForge/issues/36) |
| 4 | Dois erros de tipo passam calados com todos os tipos escritos: texto da biblioteca num parâmetro `int`, e `count`, `ord_at` e `slice` sobre um `int` | O programa errado roda (um imprime um número, o outro para em execução) | 25 e 26 | [#37](https://github.com/OmegaSoftDLL/LumeForge/issues/37), [#38](https://github.com/OmegaSoftDLL/LumeForge/issues/38) |
| 5 | `lume check` explode em tempo com `push` num laço | Um programa certo de 40 linhas não pode ser conferido: morto aos 120 s | 19 | [#32](https://github.com/OmegaSoftDLL/LumeForge/issues/32) |
| 6 | O banco sem servidor guarda a tabela inteira na memória e grava uma mudança por vez | Limita o número de clientes e obriga a uma só máquina | 24 | [#9](https://github.com/OmegaSoftDLL/LumeForge/issues/9) |
| 7 | Expressão regular sem motor de tempo linear | 26 letras num padrão comum levam mais de 45 s; com limite, a resposta é "limite atingido" | 6 | [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19) |
| 8 | Nenhum programa que usa `std/http` ou `std/httpd` tem certificado inteiro | O servidor do LumeForge não pode ser entregue com `.lcert` por duas leis do `std/deflate` | 4 | [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17) |
| 9 | Entregas intermediárias não podem ser baixadas | A busca pela entrega em que algo quebrou não funciona: a 1.3.0 pública não roda dentro da caixa do `std/confine` (medido em 28/12), e só a partir da 2026.52.4 roda | P4 | [#7](https://github.com/OmegaSoftDLL/LumeForge/issues/7) |
| 10 | `httpd_openapi` não descreve um serviço real | A descrição do serviço continua escrita à mão | 20 | [#33](https://github.com/OmegaSoftDLL/LumeForge/issues/33) |
| 11 | Pasta de `write:` continua gravável na caixa, no Windows | Uma execução confinada herda permissão da anterior | 18 | [#31](https://github.com/OmegaSoftDLL/LumeForge/issues/31) |
| 12 | O nome `secret` num parâmetro faz a função ser recusada; o mesmo valor num registro ou num `let` passa | A proteção contra vazamento por tempo se perde num passo, e nada avisa | 27 | [#39](https://github.com/OmegaSoftDLL/LumeForge/issues/39) |
| 13 | O manual diz três coisas que não valem: o exemplo do `T0001`, um módulo que não se pode usar e dois que levam minutos na primeira conferência | Quem confia no manual, ou uma máquina de testes recém-instalada, para ali | 28 a 30 | [#40](https://github.com/OmegaSoftDLL/LumeForge/issues/40), [#41](https://github.com/OmegaSoftDLL/LumeForge/issues/41), [#42](https://github.com/OmegaSoftDLL/LumeForge/issues/42) |
| 14 | O `lume fuzz` não é guiado por uma corrente de `and` | Um leitor de formato protegido por `a and b and c` recebe `ok` sem nunca ter sido testado por dentro | 31 | [#43](https://github.com/OmegaSoftDLL/LumeForge/issues/43) |
| 15 | Uma lei provada sobre `a or b` não passa no `lume certify` | O arquivo inteiro reprova no `lume verify`, e a lei tem de sair | 32 | [#44](https://github.com/OmegaSoftDLL/LumeForge/issues/44) |
| 16 | `gunzip_str_max` para o programa, e a ajuda diz que responde `ok 0` | É a função que um serviço escolhe para dados de estranhos: um pedido ruim derruba o processo | 33 | [#45](https://github.com/OmegaSoftDLL/LumeForge/issues/45) |
| 17 | SHA-384, SHA-512 e SHA-3 não compilam para WebAssembly; SHA-256 compila | Uma página ou plugin que confere um desses resumos não pode ser escrito | 34 | [#46](https://github.com/OmegaSoftDLL/LumeForge/issues/46) |
| 18 | No Windows, uma caixa interrompida deixa sua linha de permissão na pasta para sempre, e dar a pasta da Lume custa uns 7 s por caixa | As linhas se acumulam na instalação (27 na nossa) e cada tarefa fica mais lenta | 37 | [#50](https://github.com/OmegaSoftDLL/LumeForge/issues/50) |
| 19 | Sem bytes aleatórios em `wasm32-wasi` | Sessões, senhas e JWT param em execução; a construção não avisa | 35 | [#48](https://github.com/OmegaSoftDLL/LumeForge/issues/48) |
| 20 | O cliente que o `lume new client` escreve não compila para uma página | A página escreve à mão caminhos, campos e leitura do JSON que o gerador já conhece | 40 | [#52](https://github.com/OmegaSoftDLL/LumeForge/issues/52) |
| 21 | Uma promessa falsa para todo texto não é recusada pelo `lume prove`, só fica sem decisão, com status 0 | Quem lê só o status acha que passou; `--strict` recusa, sem o contraexemplo | 41 | [#53](https://github.com/OmegaSoftDLL/LumeForge/issues/53) |
| 22 | O que o navegador entrega de uma passkey nova não é o que o `std/webauthn` recebe | Falta uma peça no meio, que existe em outro módulo e o manual não aponta | 42 | [#54](https://github.com/OmegaSoftDLL/LumeForge/issues/54) |
| 23 | Uma página de `std/web` não tem teste: `lume test --target=wasm32-web-dom` diz navegador e roda em Node | As telas em WebAssembly são conferidas à mão | 43 | [#55](https://github.com/OmegaSoftDLL/LumeForge/issues/55) |
| 24 | `lume check` aceita uma `cell[T]` onde se pede `T`, e `T` onde se pede `cell[T]` | Esquecer o `.get()` passa em silêncio, mesmo com todos os tipos escritos, e o programa para ao rodar | 44 | [#56](https://github.com/OmegaSoftDLL/LumeForge/issues/56) |

## Itens abertos

### 1. Um contrato provado no próprio arquivo vira `runtime_checked` em quem o usa junto com `std/table` — [#12](https://github.com/OmegaSoftDLL/LumeForge/issues/12)

- **Programa:** `study/v1_rank.src` e `study/v1_user.src`
- **Comando:** `lume certify study/v1_rank.src` e `lume certify study/v1_user.src`
- **Esperado:** o contrato de `rank` com o mesmo estado nos dois.
- **Aconteceu:** `proven` no arquivo dele; `runtime_checked` no arquivo que o usa, e `lume verify` diz `not proven in imported modules: rank`. Sem `use std/table`, ou com três comparações em vez de quatro, é `proven`.
- **Por que importa:** as regras do LumeForge ficam no módulo `core`, provadas lá; todo módulo que usa `core` e `std/persist` mostra `core_role_rank` como não provado. O certificado do motor de vereditos (fase 6) não pode dizer isso de algo provado.
- **O que não fazemos:** não reescrevemos a regra para caber (seria contorno). `core` segue provado no próprio arquivo; a fase 6 espera esta issue.
- **Pronto quando:** `lume certify study/v1_user.src` responde `proven` para `rank`.

### 2. `lume prove` decide a lei que diz "é verdadeiro" e não a gêmea que diz "é falso" — [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15) — **resolvido na 2026.52.6: a lei voltou ao `core/rules.src`**

- **Programa:** `study/l1.src`
- **Comando:** `lume prove study/l1.src`
- **Esperado:** as duas leis `proven` (são as duas metades de uma frase).
- **Aconteceu:** `past_its_time_is_free` é `proven`; `before_its_time_is_kept` (`not free(..)`, ou `free(..) == false`) é `runtime_checked`, sem contraexemplo. E `lume verify` falha no arquivo que tem a lei.
- **Por que importa:** é a regra da fila: um trabalho antes do prazo é de quem o pegou. A metade que protege o executor é a que não se prova.
- **O que não fazemos:** a lei não foi reescrita numa forma que o provador aceite. Ela saiu de `core/rules.src` com um comentário e o número da issue, a regra fica garantida por teste (`test_jobs`), e a lei volta como está escrita quando a issue fechar.
- **Pronto quando:** `lume prove study/l1.src` responde `proven` nas duas.

### 3. `lume prove` não decide uma lei sobre uma função que ramifica num argumento `bool` — [#16](https://github.com/OmegaSoftDLL/LumeForge/issues/16) — **resolvido na 2026.52.6: a lei voltou ao `core/rules.src`**

- **Programa:** `study/l2.src`
- **Comando:** `lume prove study/l2.src`
- **Esperado:** as duas leis `proven` (é a mesma regra, uma com `bool`, outra com `int`).
- **Aconteceu:** com `was: bool` a lei é `runtime_checked`, sem contraexemplo; com `was: int` é `proven`. Visto na entrega 2026.52.2.
- **Por que importa:** o estado de uma lacuna é `core_gap_state(cases, passes, fails, was_closed: bool)`. "Um caso que falha mantém a lacuna aberta" e "lacuna fechada que falha de novo é reaberta" são as duas leis que o produto promete, e as duas que não se provam.
- **O que não fazemos:** o parâmetro não virou `int` para agradar o provador. As duas leis saíram de `core/rules.src` com um comentário e o número da issue, a regra fica garantida por teste (`test_gap_states`), e voltam como estão escritas quando a issue fechar.
- **Pronto quando:** `lume prove study/l2.src` responde `proven` nas duas.

### 4. Um programa que usa `std/deflate` não consegue certificado inteiro: duas leis da biblioteca não se provam — [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17)

- **Programa:** `study/c1.src`
- **Comando:** `lume build --cert study/c1.src -o c1`
- **Esperado:** status 0, certificado inteiro.
- **Aconteceu:** status 3; `not proven, in modules of the library of Lume: inflate_gives_the_bytes_of_the_stream, deflate_stands_for_its_input`. `lume prove` no próprio `deflate.src` dá as duas como `runtime_checked` e as outras 19 como `proven`. Visto na 2026.52.3.
- **Por que importa:** o LumeForge recebe projetos em `.tar.gz`. Com a #12 fechada, `lume build --cert api/main.src` prova todos os contratos e leis do LumeForge; o certificado só é recusado por essas duas leis da biblioteca.
- **O que não fazemos:** não usamos `--except=...` para chamar o certificado de inteiro, nem tiramos o gzip do produto. O certificado do servidor espera esta issue.
- **Mais exemplos (2026.52.5):**
  - `study/c2.src` nem cita `std/deflate`: pede uma página com `std/http` (`http_request_policy`), e `lume build --cert study/c2.src -o c2` termina com status 3 pelas mesmas duas leis.
  - Módulos da biblioteca que fazem `use deflate` e levam as duas leis a quem os usa: `http`, `httpd`, `grpc`, `kafka`, `otlp`, `saml`, `ocimage`, `zstd`, `dataset`, `discover`, `lpkgreg`, `userpkg`, `mnist`, `uiemoji`. Ou seja: todo cliente e todo serviço HTTP escrito em Lume tem certificado recusado pelo `lume verify-binary`.
  - Rodamos `lume prove` em cada um dos 21 módulos da biblioteca que têm `law`: só essas duas ficam `runtime_checked` (reaparecem em `saml.src`: 72 provadas e as mesmas 2). Provadas as duas, a biblioteca não tem lei sem prova.
- **Pronto quando:** `lume build --cert study/c1.src -o c1` termina com status 0.

### 5. MCP: não há módulo da biblioteca para servir ferramentas, e o manual não leva a `io_read_byte` nem a `json_lines_in` — [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18) — **resolvido na 2026.52.5** (`std/mcp`)

- **Programa:** `mcp/mcp.src` e `forge mcp` em `cli/forge.src` (o protocolo escrito à mão sobre `std/json`).
- **Comando:** `lume manual ai for mcp`, `for stdin`, `for input`, `for agent`, `for tool`, `for lines`.
- **Esperado:** uma linha que aponte para a entrada padrão (`io_read_byte`, `readall`, `std/sse`) e para MCP.
- **Aconteceu:** as seis respondem `no line has '...'`; nenhuma das 70 linhas cita esses nomes. Existe o comando `lume mcp ARQUIVO` (MCP do compilador), mas nenhum módulo para um programa servir as suas ferramentas. Nós mesmos concluímos, errado, que não havia leitura da entrada padrão.
- **Por que importa:** dois projetos da família escreveram JSON-RPC, `initialize`, `tools/list`, `tools/call` e os dois transportes à mão, cada um com a sua leitura do protocolo.
- **O que não fazemos:** nada foi contornado; o LumeForge serve MCP com o que a biblioteca tem hoje. É pedido, e o produto não espera por ele.
- **Pronto quando:** `lume manual ai for stdin` e `lume manual ai for mcp` respondem com uma linha, e um programa de dez linhas serve uma ferramenta pela entrada padrão.

### 6. `std/regex`: uma busca não tem limite de trabalho (77 s para 24 letras), e não há função que teste um padrão — [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19)

- **Programa:** `study/r1.src`
- **Comando:** `lume run study/r1.src bad` e `lume run study/r1.src slow 24`
- **Esperado:** um padrão digitado por uma pessoa pode ser testado e buscado sem risco para o programa.
- **Aconteceu:** `re_search("(", ..)` encerra o programa com status 3 (dá para capturar com `__lume_p_tbody`, nome que a referência só cita de passagem). `(a+)+$` contra 18, 22 e 24 letras leva 1,3 s, 20 s e 77 s; nada limita passos nem tempo.
- **Por que importa:** no LumeForge a equipe escreve a assinatura de uma mensagem de erro; com expressão regular, uma assinatura de vinte caracteres para um worker do serviço por mais de um minuto, para todas as equipes.
- **O que não fazemos:** nenhum casador próprio, nenhuma "limpeza" de padrão à mão, nenhum processo por busca. Desde a 2026.52.5 uma assinatura do LumeForge pode ser um padrão (`re:` na frente), conferido com `re_check` e buscado com `re_search_max` de 100000 passos; busca que bate no limite conta como "não casa". O limite sai quando o motor não retroceder.
- **Na 2026.52.5:** chegaram `re_check(p)` e `re_search_max(p, s, passos)` (e as irmãs `_max`). `re_search_max("(a+)+$", 26 letras + "b", 100000)` responde em 28 ms com `limit` verdadeiro. **Segue aberto o motor:** sem limite pedido, a busca continua dobrando de tempo a cada letra.
- **Mais exemplos (`study/r2.src`, compilado; `r2 slow K N`), nenhum com retrovisor nem lookahead:**

  | padrão | texto | 14 | 18 | 22 | 26 letras |
  |---|---|---|---|---|---|
  | `(a+)+$` | `aaa..ab` | 94 ms | 1,5 s | 23,0 s | mais de 45 s |
  | `(a*)*b` | `aaa..a` | 112 ms | 1,8 s | 26,7 s | mais de 45 s |
  | `(a\|a)*c` | `aaa..a` | 139 ms | 1,7 s | 33,5 s | mais de 45 s |
  | `^(\w+\s?)*$` | `aaa..a!` | 72 ms | 1,1 s | 16,8 s | mais de 45 s |
  | `(a\|aa)+$` | `aaa..ab` | 10 ms | 74 ms | 529 ms | 3,6 s |
  | `a*a*a*a*a*c` | `aaa..a` | 15 ms | 68 ms | 168 ms | 400 ms |

  O quarto é o que uma pessoa escreve para "palavras separadas por espaço".
- **Por que o limite sozinho não encerra:** com `re_search_max` o serviço fica seguro, mas a resposta para a equipe é "limite atingido" num padrão e num texto de 26 letras que têm resposta simples (não casa). O número de passos é um chute nosso: baixo recusa padrão bom numa mensagem longa do compilador, alto é a espera da tabela.
- **Mais um, do `re_check` (`r2 bad 3`):** `re_check("a{2,1}")` responde `""` e a busca não casa nada; mínimo acima do máximo é padrão recusado em outros motores.
- **Pronto quando (o que resta):** `r2 slow K 26` responde em milissegundos para K de 1 a 5 sem limite pedido.
- **Pronto quando:** `lume run study/r1.src slow 24` responde em milissegundos ou diz que o limite foi atingido, e um padrão pode ser testado por uma função da `std/regex`.

### 7. A forma segura de capturar uma falha (`__lume_p_tbody`) não se acha: nenhuma linha no manual, nome com dois sublinhados — [#20](https://github.com/OmegaSoftDLL/LumeForge/issues/20) — **resolvido na 2026.52.5** (`std/failure`)

- **Programa:** qualquer um que chame `match __lume_p_tbody(fn(u) => trabalho(u))` (rodamos com `std/regex` e um padrão malformado: o programa segue).
- **Comando:** `lume manual ai for try`, `for catch`, `for fail`, `for failure`, `for error`, `for recover`; `lume explain try`.
- **Esperado:** uma linha que leve à captura de falha.
- **Aconteceu:** todas respondem `no line has '...'`. `lume explain ctfail` fala em "try"; `__lume_p_tbody` aparece uma vez, numa frase sobre nomes que começam com `__`.
- **Por que importa:** um serviço não pode encerrar porque um pedido trouxe um texto que a biblioteca recusa. Concluímos, errado, que a Lume não capturava falha.
- **O que não fazemos:** não usamos `__lume_p_tbody` no LumeForge: um nome desse formato pode mudar sem aviso.
- **Pronto quando:** `lume manual ai for failure` responde com uma linha, e o nome que ela dá é um que um programa pode usar.

### 8. `lume prove` não diz por que não decidiu uma lei — [#21](https://github.com/OmegaSoftDLL/LumeForge/issues/21) — **resolvido na 2026.52.6** (`"why"` na resposta do `lume prove --json`)

- **Programa:** `study/l2.src` (e `study/l1.src`)
- **Comando:** `lume prove study/l2.src`
- **Esperado:** o motivo de a lei ficar sem prova.
- **Aconteceu:** `"status":"runtime_checked"` com `"counterexample":""` e nada mais. Para achar que a causa da #16 é o argumento `bool` escrevemos cinco variações do programa à mão.
- **Por que importa:** lei não decidida reprova no `lume verify`. Quem a escreveu precisa saber se muda a lei, muda a função ou relata um limite do provador; hoje os três casos têm a mesma cara.
- **O que não fazemos:** não reescrevemos a lei até alguma forma passar.
- **Mais exemplos (2026.52.5, `study/p3.src`, sete leis verdadeiras de sete formas; quatro provadas, três não):**
  - `law a_sum_is_not_negative(n: int) = if n >= 0 then sum_to(n) >= 0 else 1 == 1`, com `sum_to` recursiva;
  - `law one_more_letter(s: str) = count(longer(s)) == count(s) + 1`, com `longer(s) = s + "a"`;
  - `law the_bigger_is_one_of_them(a: int, b: int) = bigger(a, b) == a or bigger(a, b) == b`, com `bigger` um `if a > b`.

  As três recebem a mesma linha, `"status":"runtime_checked","counterexample":""`, e pelo que adivinhamos têm três causas diferentes: falta de indução, texto fora da aritmética do provador, e uma função não aberta debaixo de um `or`. Quem escreveu não sabe qual é limite do provador para relatar e qual é lei para escrever de outro jeito. Provadas no mesmo arquivo, para contraste: `x * x >= 0`, `x % 2` é 0 ou 1, o tamanho de uma lista de um, `a * b >= a` para positivos.
  - Pedido concreto: um membro a mais em cada prova não `proven`, por exemplo `"why":"recursion: sum_to calls itself; no induction is tried"`. Vale igual para o `lume certify` quando um termo não é conferido ([#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26)).
- **Pronto quando:** `lume prove study/l2.src` diz onde a prova parou, sem um segundo programa.

### 9. Chaves num texto: o que `}}` escreve depende do resto do literal, e mover um `+` muda a saída — [#22](https://github.com/OmegaSoftDLL/LumeForge/issues/22) — **por opção na 2026.52.6** (`[check] braces = "error"` no `lume.toml`, ou `LUME_W0006=error`)

- **Programa:** `study/b1.src`
- **Comando:** `lume run study/b1.src`
- **Esperado:** as linhas 2 e 4, que são o mesmo texto cortado em lugares diferentes por um `+`, escrevem o mesmo.
- **Aconteceu:** a linha 2 escreve `{"a":{"b":1}}`; a linha 4 escreve `{"a":{"b":1}` (falta uma chave), com o aviso W0006.
- **Por que importa:** JSON escrito à mão é cortado por `+` onde entra um valor. No LumeForge uma resposta de erro da CLI e um pedido de teste saíram com uma chave a menos; o programa compilou e rodou.
- **O que não fazemos:** não evitamos chaves em texto; onde importa, o JSON é feito com `std/json`.
- **Mais exemplos (2026.52.5, `study/b2.src`, dezenove textos; `n` vale 7):**

  | literal | escreve | |
  |---|---|---|
  | `"}}"` | `}` | W0006 |
  | `"}}}}"` | `}}` | |
  | `"{{}}"` | `{}` | |
  | `"{n}}}"` | `7}` | |
  | `"{n}" + "}}"` | `7}` | W0006 |
  | `"{\"a\":1}}"` | `{"a":1}}` | **duas chaves** |
  | `"{\"a\":" + "1}}"` | `{"a":1}` | uma chave, W0006 |
  | `"{ }}"` | `{ }}` | **duas chaves** |
  | `"{1}}"` | `1}` | `{1}` vira buraco |

  Em toda linha, menos as em negrito, `}}` escreve uma `}`. Nas em negrito veio antes, no mesmo literal, uma `{` que não é buraco, e dali em diante `}}` escreve duas. O que `}}` escreve é decidido por algo que pode estar quarenta caracteres à esquerda, e muda quando entra um `+` no meio.
- **A regra única que pedimos:** num texto `{{` escreve `{` e `}}` escreve `}`, sempre, seja o que for que o literal tenha antes; `{` que não abre buraco e `}` que não fecha nenhum são aceitas em todo lugar ou recusadas em todo lugar, pela mesma regra dos dois lados. As linhas em negrito mudariam de saída, então pedem um aviso por uma entrega, como o W0006 faz hoje do outro lado.
- **Pronto quando:** as linhas 2 e 4 de `study/b1.src` escrevem o mesmo texto, ou a linha 4 não compila.

### 10. `std/httpd`: as rotas de um serviço não dão a sua descrição OpenAPI — [#23](https://github.com/OmegaSoftDLL/LumeForge/issues/23) — **resolvido na 2026.52.6** (`httpd_openapi`)

- **Programa:** `openapi/openapi.src` (a descrição escrita à mão) e `client/lfapi.src` (o cliente que `lume new client` escreve dela).
- **Comando:** `lume explain httpd_openapi`, `openapi_write`, `httpd_describe`.
- **Esperado:** uma função que dê a descrição a partir das rotas declaradas.
- **Aconteceu:** nenhuma existe. O caminho inverso existe e funciona: `lume new client` escreveu 17 funções e 14 tipos, e o cliente falou com o serviço na primeira execução.
- **Por que importa:** cada rota é dita duas vezes (`httpd_route` e a descrição), e as duas podem divergir.
- **O que não fazemos:** nada foi contornado; a descrição é feita com `std/json` e um teste escreve o cliente de novo e chama o serviço com ele. É pedido, e o produto não espera por ele.
- **Pronto quando:** um serviço de três rotas dá a sua descrição sem uma segunda lista delas.
### 11. `std/http`: nenhuma política impede o cliente de ir para dentro da rede quando o endereço foi escrito por outra pessoa (SSRF) — [#24](https://github.com/OmegaSoftDLL/LumeForge/issues/24) — **resolvido na 2026.52.6** (política `"https+public"`)

- **Programa:** `study/h1.src`
- **Comando:** `lume run study/h1.src`
- **Esperado:** na política mais estrita, um endereço que leva a esta máquina ou à rede interna é recusado sem tentativa de conexão.
- **Aconteceu:** `https://127.0.0.1:9/` e `https://localhost:9/` respondem `cannot connect`: o cliente tentou. As três políticas olham só o esquema (`http`/`https`). `https://[::1]:9/` é `bad URL` (literal IPv6 não é lido).
- **Por que importa:** webhook, avatar ou link digitado por um cliente é endereço escrito por outra pessoa; com isso o serviço serve para olhar a própria rede (inclusive `169.254.169.254`). Checagem no texto do endereço não vale: o nome é resolvido de novo na conexão, e um redirecionamento leva a outro lugar.
- **O que não fazemos:** nenhuma checagem própria do host, nenhum resolvedor ao lado do cliente. **Os webhooks que o LumeForge envia (fase 11) esperam esta issue.**
- **Pronto quando:** `lume run study/h1.src`, com o transporte novo, diz nas linhas 2 e 3 que o endereço não é público, sem tentar conectar.
### 12. `use a/b` é achado na pasta acima do projeto, fora dele, e a referência não diz onde um módulo é procurado — [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) — **resolvido na 2026.52.6** (aviso `W0021` com o caminho e a ordem de busca)

- **Programa:** `study/up/` (`lib/m.src` e o projeto `proj/` com `lume.toml` próprio)
- **Comando:** `cd study/up/proj && lume run a.src`
- **Esperado:** módulo não encontrado: não há `lib/` no projeto nem em `lume_modules`.
- **Aconteceu:** imprime `1`: o módulo veio da pasta de cima. Três pastas abaixo não acha.
- **Por que importa:** escrevemos `use forgedb/forgedb` onde era `use forgedb`; compilou e os testes passaram com um fonte que não era o pacote instalado nem o hash do `lume.lock`, sem aviso. O mesmo projeto, copiado uma pasta abaixo, não compila.
- **O que não fazemos:** nada depende disso; o exemplo usa `use forgedb`.
- **Pronto quando:** o comando acima diz que o módulo não foi encontrado (ou avisa com o caminho), e a referência traz a ordem de busca.
### 13. `lume certify` não confere o termo de prova de uma lei que o `lume prove` agora prova, e o `lume verify` reprova o arquivo — [#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26) — **resolvido na 2026.52.6**

- **Programa:** `study/l1.src` e `study/l2.src`
- **Comando:** `lume prove study/l2.src` e `lume certify study/l2.src` (entrega 2026.52.4)
- **Esperado:** o que o provador prova, o certificado confere.
- **Aconteceu:** `prove`: 2 de 2. `certify`: `"badge":"unverified"`, status 3, com `"checked":false` no termo `(if false (== 3 1) (== 1 1))` (e, no `l1`, `(== (< until now) 0)`). A resposta não diz qual termo foi recusado nem por quê; achamos contando `"checked":false`.
- **Por que importa:** `lume verify` é o portão de todo arquivo do LumeForge. As três leis voltaram ao `core/rules.src` (24 de 24 provadas) e o arquivo reprovou; saíram de novo.
- **O que não fazemos:** não reescrevemos as leis com `0` e `1` no lugar do `bool`.
- **Pronto quando:** `lume certify study/l1.src` e `study/l2.src` terminam com status 0, e `lume verify core/rules.src` passa com as três leis.
### 14. `std/confine` no Windows recusa `write: [pasta]`; no Linux o programa confinado escreve ali e em mais nenhum lugar — [#27](https://github.com/OmegaSoftDLL/LumeForge/issues/27) — **respondido na 2026.52.6; o que resta é o item 18**

- **Programa:** `study/e5.src`
- **Comando:** `lume run study/e5.src LUME INSTALAÇÃO PASTA` (PASTA: uma pasta de quem chama, fora da caixa)
- **Esperado:** o mesmo nos dois sistemas: `wrote 1`, o arquivo está lá, e sem a pasta em `write:` `wrote 0`.
- **Aconteceu:** Linux: exatamente isso. Windows: a chamada inteira é recusada, `ok=0 status=-1`, `write folders are not granted on Windows (a container writes only where the folder is marked for it)`; o programa nem roda.
- **Por que importa:** o executor do LumeForge quer dar ao `lume` confinado uma pasta para guardar o que compila entre dois trabalhos da mesma entrega, e outra onde o trabalho deixa o que produziu. Hoje as duas ficam dentro da caixa, que é jogada fora ao fechar, e o executor copia para fora depois de cada trabalho.
- **O que não fazemos:** não mexemos nos direitos de uma pasta à mão (`icacls`) a partir do nosso programa, nem fazemos um segundo executor para Windows. O executor escreve só na caixa, nos dois sistemas.
- **Pronto quando:** `lume run study/e5.src LUME INSTALAÇÃO PASTA` imprime no Windows o mesmo que no Linux.
### 15. `lume check`: um erro de nome num arquivo que usa `std/tls` ou `std/http` é apontado no `lchameleon.src` da instalação, não no arquivo — [#28](https://github.com/OmegaSoftDLL/LumeForge/issues/28) — **resolvido na 2026.52.6**

- **Programa:** `study/n1.src`
- **Comando:** `lume check study/n1.src` (entrega 2026.52.5, Windows e Linux)
- **Esperado:** `study/n1.src:4:26: R0200` (a linha 4 tem um buraco `{x}` com um nome que não existe).
- **Aconteceu:** `/c/Lume/compiler/stage1/lchameleon.src:1721:3: R0200: name error: undefined variable 'x'`. Sem o `use`, ou com `std/httpd`, `std/dns`, `std/h2wire`, `std/deflate`, `std/netctl`, `std/persist` ou `std/session` no lugar, o lugar sai certo; com `std/tls` ou `std/http` sai errado. Um erro de tipo (T2001) no mesmo arquivo sai no lugar certo. Chega também ao arquivo que importa o que tem o erro.
- **Por que importa:** perdemos o lugar de um erro ao escrever o executor: a mensagem mandou ler um arquivo do compilador em que não tocamos. Quem é novo lê "a instalação quebrou". E o LumeForge mostra essas mensagens às equipes e acha a lacuna pelo código e pelo texto da mensagem.
- **O que não fazemos:** nenhuma busca nossa pelo nome que a mensagem dá.
- **Pronto quando:** `lume check study/n1.src` responde `study/n1.src:4:26: R0200`.

### 16. `std/persist` não consegue mudar uma tabela dentro de uma caixa do `std/confine` no Windows (`cannot write ….lock`); no Linux consegue — [#29](https://github.com/OmegaSoftDLL/LumeForge/issues/29) — **resolvido na 2026.52.7**

- **Programa:** `study/k1.src`
- **Comando:** `lume run study/k1.src LUME INSTALAÇÃO` (entrega 2026.52.5, Windows e Linux)
- **Esperado:** nos dois sistemas `open 1 [] change 1 [] plain file 1`: o cabeçalho do `std/confine` diz que a pasta da caixa é o único lugar onde o programa pode escrever.
- **Aconteceu:** Windows: `open 1 [] change 0 [cannot write t.tbl.lock] plain file 1`; Linux: `open 1 [] change 1 [] plain file 1`. A tabela abre, o arquivo comum é escrito, e a mudança é recusada na trava. Fora da caixa, no Windows, o mesmo programa muda a tabela. No `persist.src` a trava é `pf_open(path + ".lock", 66)` seguido de `pf_lockgo` (chamada 73); um dos dois é recusado dentro do AppContainer.
- **Por que importa:** o executor roda cada trabalho numa caixa. Na rodada do LumeForge sobre as próprias fontes (65 trabalhos, Windows), 63 bateram com o feito à mão; os dois que diferiram foram `lume test queue/queue.src` e `lume test answers/answers.src`, com 9 testes cada falhando em `cannot write …/tenant.tbl.lock`. Uma equipe num executor Windows veria uma regressão que não está no código dela.
- **O que não fazemos:** nenhuma trava nossa, nenhum outro lugar para os dados, nenhuma execução fora da caixa. O executor Windows fica como está.
- **Pronto quando:** `lume run study/k1.src LUME INSTALAÇÃO` responde `change 1 []` no Windows como no Linux.### Onde a Lume custou no LumeForge, e a issue de cada ponto (27/12/2026)

### 17. `lume check`: um texto dado a um parâmetro escrito `int` responde `T0604` onde respondia `T2001`, e a dica pede o tipo que já está escrito — [#30](https://github.com/OmegaSoftDLL/LumeForge/issues/30)

- **Programa:** `study/t1.src`
- **Comando:** `lume check study/t1.src` (entrega 2026.52.6, Windows e Linux; na 2026.52.5 o mesmo arquivo respondia `T2001`)
- **Esperado:** `t1.src:4:7: T2001: type error: argument 1 of 'half' has type str but parameter 'x' expects int`, como em toda entrega até a 52.5: o tipo do parâmetro está escrito.
- **Aconteceu:** `t1.src:4:7: T0604: ... 'half' uses that parameter with the operator '/'; arithmetic needs numbers (fix-it: `toint(s)` reads an int from a str, or write the type of the parameter)`. Com `x + 1` ou `x` sozinho no corpo, a resposta é `T2001` como antes; com `/` é `T0604`, com ou sem tipo. O `what-may-break.md` da 52.6 fala só do parâmetro sem tipo.
- **Por que importa:** o LumeForge guarda, para cada caso, o código e o texto da falha esperada, e acha a lacuna de um erro colado pelo código e pelo texto. O nosso próprio teste esperava `T2001` deste programa e deixou de ser atendido na 52.6, sem linha na lista do que pode quebrar. Uma equipe que troca de entrega vê casos "regredirem" sem nada errado no código dela.
- **O que não fazemos:** nenhuma tabela nossa de código velho para novo. O teste passou a usar a forma com `+`, cujo código não mudou; este arquivo guarda a forma com `/`.
- **Pronto quando:** `lume check study/t1.src` responde `T2001`, ou o `what-may-break.md` diz que o `T0604` vem antes do `T2001` e a dica deixa de pedir um tipo que está lá.

### 18. `std/confine` no Windows: a pasta dada em `write:` a uma execução continua gravável nas execuções seguintes da mesma caixa; no Linux é da execução — [#31](https://github.com/OmegaSoftDLL/LumeForge/issues/31)

- **Programa:** `study/e6.src` (e a última linha de `study/e5.src`)
- **Comando:** `lume run study/e6.src LUME INSTALAÇÃO PASTA` (entrega 2026.52.6)
- **Esperado:** o mesmo nos dois sistemas: os limites são argumento de cada `confine_run_in`.
- **Aconteceu:** "box A again, the folder not given": **1 no Windows, 0 no Linux**. Nas outras quatro linhas os dois sistemas concordam (a concessão não alcança outra caixa, nem depois de a primeira fechar). O `what-may-break.md` diz que a linha da pasta é tirada "quando a caixa fecha": foi construído assim.
- **Por que importa:** quem usa uma caixa para vários passos e dá a pasta só ao primeiro (o build grava a saída; o teste seguinte não pode tocar nela) está protegido no Linux e não no Windows, sem erro. O executor do LumeForge faz uma caixa por trabalho, então hoje não é alcançado.
- **O que não fazemos:** nada nosso tira a concessão entre execuções.
- **Pronto quando:** a segunda linha do `e6` imprime 0 no Windows, ou o cabeçalho do `std/confine` diz que no Windows o `write:` é da caixa e não da execução.

### 19. `lume check`: uma função com 8 `push` num laço leva 12 s na passagem "one owner that changes a buffer"; com 16 sob um `if` a ferramenta é morta aos 120 s — [#32](https://github.com/OmegaSoftDLL/LumeForge/issues/32)

- **Programas:** `study/o1.src` (8 `push`), `study/o2.src` (16, cada um sob um `if`), `study/o3.src` (as mesmas linhas por compreensão)
- **Comando:** `lume check --timings study/o1.src` (entrega 2026.52.6, Windows e Linux)
- **Esperado:** tempo que cresce com o tamanho da função.
- **Aconteceu:** a passagem `ocheck: one owner that changes a buffer` leva, para 1, 2, 4, 8, 16 e 32 linhas de `push` num só laço de uma só função: 0,1 s, 0,4 s, 1,8 s, **12,2 s** (23,1 s no Linux), 32 s, 75 s. Com um `if` antes de cada `push`: 0,1 s, 0,2 s, 1,5 s, 24,7 s; com 16 (`o2.src`, 40 linhas ao todo) o `lume check` não responde: aos 120 s diz `native driver tool lcaas killed by timeout after 120s` e termina com status 3, nos dois sistemas. O `o3.src` faz as mesmas linhas com oito compreensões juntadas: milissegundos na mesma passagem. Vinte funções pequenas num arquivo: 26 ms por compreensão; 0,4 s com `push` de um inteiro; 1,1 s com `push` de um construtor; 3,7 s com um segundo laço dentro; 7,0 s com três `push` num `if`/`else`.
- **Como chegamos:** o executor rodou todos os fontes de uma aplicação nossa (506 arquivos) e um trabalho bateu nos 120 s. O `--timings` mostrou 75 s dos 82 s nessa passagem, e o custo vinha de um módulo de 712 linhas que desenha com `var`, `for` e `push`; cada módulo que o importa paga uns 30 s. Nos arquivos do LumeForge, escritos com `let .. in` e recursão, a passagem leva 1 a 2 s.
- **Por que importa:** `var out = []` / `for` / `out.push(..)` é como o manual monta uma lista e como escreve quem vem de outra linguagem. O preço não aparece onde é pago: paga cada arquivo que importa o módulo, a cada verificação a frio, e com 16 linhas a ferramenta para de responder. Para o LumeForge isso decide o limite de tempo do executor.
- **O que não fazemos:** não reescrevemos esse código como compreensão para caber, nem subimos o limite para esconder.
- **Pronto quando:** `lume check study/o2.src` responde OK, e a passagem no `o1.src` leva um tempo próximo do `o3.src`.

### 20. `httpd_openapi` ainda não descreve um serviço que responde listas, lê formulários, responde 201 e tem páginas — [#33](https://github.com/OmegaSoftDLL/LumeForge/issues/33)

- **Programa:** `study/d1.src` (quatro rotas como as do LumeForge: lista de lacunas, uma lacuna, lacuna criada por formulário com 201, uma página para pessoas)
- **Comandos:** `lume run study/d1.src > d1.json` e `lume new client d1.json d1_client.src` (entrega 2026.52.6)
- **Esperado:** um cliente como o que o `lume new client` escreve da nossa descrição à mão: `lfapi_gaps(c) -> [LfapiGap]`, `lfapi_gap_add(c, payload) -> LfapiMade`, sem as páginas.
- **Aconteceu:** `d1_client_get_api_gaps(c) -> int`, `d1_client_post_api_gaps(c)` sem payload, `d1_client_get_app_gaps(c) -> int`. Faltam sete coisas: (1) resposta que é lista (9 das nossas 24 operações); (2) status diferente de 200; (3) corpo de formulário (só `httpd_json_route` tem corpo, e é JSON); (4) nome de operação e de forma (sem `operationId` nem esquema nomeado: um tipo por rota); (5) membro que é lista de objetos ou objeto (`"items":{}`); (6) deixar uma rota de fora (páginas, rotas do executor, CSS entram); (7) como assinar (`Authorization: Bearer`).
- **Por que importa:** a descrição à mão (`openapi/openapi.src`, 300 linhas) e as rotas são duas listas mantidas iguais por uma pessoa; cada rota nova é escrita duas vezes. O `httpd_openapi` veio para acabar com isso (issue 23, respondida na 2026.52.6) e para um serviço assim ainda não consegue.
- **O que não fazemos:** não mudamos as rotas para corpo JSON e objeto único para caber, nem remendamos o texto JSON depois de pronto. Mantemos a descrição à mão até a resposta.
- **Pronto quando:** a descrição que o `study/d1.src` imprime, dada ao `lume new client`, escreve um cliente com lista de uma forma nomeada para `GET /api/gaps`, payload no POST, a resposta 201 e nenhuma função para `/app/gaps`.

### 21. `[check] typed = "public"`: o cliente que o `lume new client` escreve é recusado, e a biblioteca não dá nome aos valores que entrega — [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34)

- **Programas:** pasta `study/typed/`: `lume.toml` com `typed = "public"`, `y1.src` e `y2_client.src` (escrito por `lume new client d1.json y2_client.src`, sem tocar)
- **Comando:** `lume check y2_client.src` e `lume check y1.src`, nessa pasta (entrega 2026.52.6)
- **Esperado:** o que uma ferramenta da Lume escreve passa nas verificações da Lume; e um nome para escrever o tipo do pedido de uma rota, de uma tabela do `std/persist`, de um valor JSON.
- **Aconteceu:** (1) `y2_client.src:26: [T0617]: the parameter 'c' of 'y2_client_get_api_gaps' has no type written`; no cliente do LumeForge (`client/lfapi.src`) são 24 parâmetros `c` sem tipo e 12 `payload: any`. (2) `std/httpd`, `std/persist`, `std/json` e `std/session` não declaram tipo nenhum, e `any` é recusado pela mesma opção; em `y1.src`, `fn y1_home(q)`, `fn y1_home_any(q: any)`, `fn y1_rows(t)` e `fn y1_title(v)` são recusadas. Passa um registro nosso com os membros que lemos (`type Asked = {method: str, path: str}`): funciona, mas cada projeto fica com a sua cópia da forma do pedido da biblioteca.
- **No LumeForge:** a opção recusa 741 assinaturas em 28 arquivos; os nomes mais frequentes são `h` e `db` (nossos: dá para tipar), depois `q` (66, o pedido), as tabelas e suas linhas, e valores JSON.
- **O que não fazemos:** não editamos o cliente à mão nem o tiramos do projeto para ligar a opção. Ela fica desligada no LumeForge até o cliente passar. Tipar os nossos valores não espera por isto.
- **Pronto quando:** `lume check y2_client.src` passa em `study/typed/`; e o `y1.src` consegue nomear o pedido, a tabela e o valor JSON com tipos da biblioteca.

### 22. Um nome de tipo que ninguém declarou é aceito em silêncio — [#35](https://github.com/OmegaSoftDLL/LumeForge/issues/35)

- **Programa:** `study/u1.src` (`type Person = {name: str, age: int}` e `fn u1_wrong(w: Persn) -> str = w.name`: `Persn` é `Person` com uma letra a menos)
- **Comando:** `lume check study/u1.src` e `lume run study/u1.src` (entrega 2026.52.6)
- **Esperado:** um erro dizendo que `Persn` não é um tipo declarado, com o nome mais próximo, como acontece com função desconhecida.
- **Aconteceu:** `OK (Lume-Core parsed and checked)`, e o programa roda e imprime `ana`, `ana`, `7`. A função tipada com o nome desconhecido aceita registro de qualquer forma, e o resultado, tipado `str`, é o número 7. Com `Person` escrito certo as três chamadas são recusadas (T1001, T1001, T0001). O nome não é ignorado de todo: texto ou número são recusados, e um valor devolvido como `Persn` é recusado onde se pede `Person`; ele vale como um tipo próprio em que todo registro cabe.
- **Como chegamos:** tipando os valores do LumeForge, escrevemos `w: CoreWho` em nove funções de `pages/pages.src`, que não importava o módulo onde `CoreWho` é declarado. O `lume check` passou; os tipos ali não verificavam nada e nada avisou.
- **Por que importa:** um tipo num parâmetro é a promessa de que a chamada é verificada; aqui ela vale ou não conforme a grafia de um nome, em silêncio. Com `typed = "public"` (T0617) a opção fica satisfeita com qualquer palavra depois dos dois-pontos.
- **O que não fazemos:** nada para contornar na linguagem. Procuramos nos nossos arquivos nomes de tipo sem declaração ao alcance (busca nossa, à mão: nenhum restou) e pusemos o `use` que faltava.
- **Medido em 28/12 (2026.52.8, comentado na issue):** trocamos, um por vez, o tipo de um parâmetro por um nome que ninguém declarou, em cinco arquivos nossos: 93 programas. 87 foram recusados porque o valor ou o uso não cabia, nenhum deles dizendo que o nome não existe; 6 passaram em silêncio.
- **Pronto quando:** `lume check study/u1.src` recusa o programa e nomeia `Persn` como tipo não declarado.

| Custo | Issues |
|---|---|
| Descobrir o que existe: o manual não leva à entrada padrão, a MCP nem à captura de falha | [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18), [#20](https://github.com/OmegaSoftDLL/LumeForge/issues/20) |
| Provador e certificado em desacordo, e sem dizer o motivo | [#21](https://github.com/OmegaSoftDLL/LumeForge/issues/21), [#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26) |
| `std/regex` sem limite de trabalho para entrada de terceiros | [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19) |
| Chaves em texto | [#22](https://github.com/OmegaSoftDLL/LumeForge/issues/22) |
| O compilador não roda confinado: nenhum programa de terceiro roda ainda | [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) |
| Certificado do binário barrado por duas leis da `std/deflate` | [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17) |
| Endereço escrito por terceiro: `std/http` vai para dentro da rede (os webhooks de saída esperam) | [#24](https://github.com/OmegaSoftDLL/LumeForge/issues/24) |
| Descrição OpenAPI escrita à mão ao lado das rotas | [#23](https://github.com/OmegaSoftDLL/LumeForge/issues/23) |
| Módulo achado fora do projeto, sem aviso | [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) |

### 23. Dois erros de tipo apontados no lugar errado: T0001 numa linha da biblioteca e T1001 na declaração do tipo — [#36](https://github.com/OmegaSoftDLL/LumeForge/issues/36)

- **Programas:** `study/m1.src` e `study/m2.src`
- **Comando:** `lume check study/m1.src` (e `--json`); `lume check study/m2.src` (entrega 2026.52.8)
- **Esperado:** o erro no nosso arquivo, na linha onde está o engano.
- **Aconteceu:** (1) `m1.src`: `c` é `int` e a função lê `c.after` depois de chamar `persist_open`; a mensagem, certa no conteúdo, sai em `/c/Lume/compiler/stage1/persist.src:188:36` (no `--json` também). Sem a chamada do `std/persist` o mesmo engano é apontado no nosso arquivo. (2) `m2.src`: o registro sem o membro `age` está na linha 8; a mensagem é `m2.src:4:6: T1001: record type 'Person' needs field 'age'`, e a linha 4 é a declaração do tipo.
- **No LumeForge:** (1) veio como duas linhas, em `persist.src:188` e `lchameleon.src:1082`, para um parâmetro de `store/store.src`; só o nome `c` levava ao lugar. (2) o tipo está em `store` e o registro incompleto estava em `auth`: a mensagem citava `store/store.src:31:6` e não citava `auth`.
- **Por que importa:** as duas mensagens acertam o quê e calam o onde; um editor que lê o `--json` marca um arquivo da instalação ou uma declaração correta. Da família da issue 28 (erro de nome apontado na instalação), respondida na 2026.52.6.
- **O que não fazemos:** nada para contornar; procuramos à mão.
- **Terceiro caso (28/12, comentado na issue):** `study/m3.src`: um argumento errado numa instrução do próprio arquivo (`print m3_len(7)`, linhas 10 e 11) é apontado em `m3.src:6:4`, a linha onde a função é declarada, e a segunda chamada errada não é apontada. A mesma chamada dentro de uma função é apontada na linha e coluna dela.
- **Pronto quando:** `lume check study/m1.src` aponta `m1.src:7` e `lume check study/m2.src` aponta `m2.src:8`; `lume check study/m3.src` aponta as linhas 10 e 11.

### 24. O banco sem servidor: tabela inteira na memória, uma mudança por vez, uma só máquina — [#9](https://github.com/OmegaSoftDLL/LumeForge/issues/9)

- **Programas:** `study/p1.src` e `study/p2.src`
- **Comando:** `lume build study/p1.src -o p1`, depois `p1 t.tbl 100000`; `lume build study/p2.src -o p2`, depois quatro `p2 inc t.tbl 300` ao mesmo tempo.
- **Esperado:** abrir uma tabela e ler uma linha custa o que custa a linha, e programas que esperam a mesma trava dividem uma gravação em disco.
- **Aconteceu (medido de novo na 2026.52.8, Windows):**

  | linhas | gravar tudo numa mudança | abrir de novo | ler uma por chave (tabela já aberta) |
  |---|---|---|---|
  | 1.000 | 25 ms | 29 ms | 54 µs |
  | 10.000 | 199 ms | 137 ms | 67 µs |
  | 100.000 | 2.644 ms | 884 ms | 50 µs |

  Mudanças de uma linha: um programa, 300 em 5,2 s (cerca de 17 ms cada); quatro programas, 1.200 em 21,7 s (cerca de 18 ms cada). Quatro programas juntos não gravam mais por segundo do que um. Na 2026.52 tínhamos medido 31 ms com quatro. O resultado é sempre exato (`counter=1200`).
- **O que procuramos antes de pedir:** `lume manual ai for database`, `for storage`, `for table`, `for queue` e `for index`, e os nomes dos módulos da instalação. Sem servidor achamos `persist` e `kv`, e os dois guardam tudo na memória; `kv` regrava o arquivo inteiro a cada `kv_save`.
- **Por que importa:** o LumeForge é um serviço com dados só em Lume. Serve para os primeiros clientes; cada processo novo paga a abertura da tabela, e o total de gravações por segundo não cresce com mais processos.
- **O que não fazemos:** nenhum índice nosso em disco nem banco de fora.
- **O que pedimos, do menor para o maior:** (1) uma gravação em disco para todos os que esperam a trava; (2) ler uma chave sem carregar a tabela; (3) índice em disco; (4) fila, sessão e trava entre máquinas sem PostgreSQL.
- **Pronto quando:** quatro `p2 inc` ao mesmo tempo terminam em menos de metade do tempo de hoje; uma tabela de 10 milhões de linhas abre em menos de 1 s e responde uma chave em menos de 1 ms; dois servidores em máquinas diferentes usam os mesmos dados.
### 25. Um texto que uma função da biblioteca devolve é aceito por um parâmetro escrito `int` — [#37](https://github.com/OmegaSoftDLL/LumeForge/issues/37)

- **Programa:** `study/x2.src` (`x2_size(n: int)` chamada com `str_trim(t)`)
- **Comando:** `lume check study/x2.src` e `lume run study/x2.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** a chamada é recusada: `str_trim` dá um texto e o parâmetro é `int`.
- **Aconteceu:** `OK (Lume-Core parsed and checked)`, e o programa roda e imprime `3`. Com uma função nossa que diz `-> str` no lugar de `str_trim`, a mesma chamada é recusada (T0603 e T2001). Em `std/text`, `str_trim` não tem o tipo do resultado escrito.
- **Como chegamos:** o LumeForge põe um erro por vez nos seus próprios programas e conta o que o compilador aceita. De 444 programas errados feitos de cinco arquivos nossos, a Lume recusou 437, sempre com código. Seis dos outros sete são o item 22; o sétimo é este.
- **Por que importa:** quem escreveu todos os tipos perde a conferência a cada chamada da biblioteca cujo resultado não tem tipo. É vizinho do item 21, mas aqui o programa errado passa calado sem que se peça `typed`.
- **O que não fazemos:** nada para contornar.
- **Pronto quando:** `lume check study/x2.src` recusa a chamada `x2_size(str_trim(t))`.

### 26. `count`, `ord_at` e `slice` aceitam um parâmetro escrito `int` — [#38](https://github.com/OmegaSoftDLL/LumeForge/issues/38)

- **Programa:** `study/x3.src`
- **Comando:** `lume check study/x3.src` e `lume run study/x3.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** três erros de tipo, um em cada função.
- **Aconteceu:** `OK (Lume-Core parsed and checked)`; o programa para em execução: `lume: type error: this operation needs a string`. O contrário, um texto dado a um operador que pede número, é recusado (T0604).
- **Por que importa:** todos os tipos estão escritos e o erro cabe numa linha, sem chamada a seguir; mesmo assim só aparece quando a linha roda.
- **O que não fazemos:** nada para contornar.
- **Pronto quando:** `lume check study/x3.src` recusa as três funções, cada uma na sua linha.

### 27. O nome `secret` num parâmetro decide a C0009; o mesmo valor num registro ou num `let` passa — [#39](https://github.com/OmegaSoftDLL/LumeForge/issues/39)

- **Programa:** `study/x1.src` (quatro funções que perguntam se um texto está vazio)
- **Comando:** `lume check study/x1.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** as quatro têm a mesma resposta, e o `lume explain C0009` leva ao texto que diz que nomes levam a regra.
- **Aconteceu:** só `x1_named` é recusada, pelo nome do parâmetro: `C0009: constant-time error: branch condition in 'x1_named' depends on a secret value`. O mesmo valor, também chamado `secret`, passa como membro de registro e num `let`; com o parâmetro chamado `key`, passa. O `lume check` aponta a linha 14 (a chamada) e o `lume build` a linha da função.
- **Por que importa:** a regra para quem só pergunta se o valor veio e deixa passar um desvio real sobre o mesmo segredo um `let` adiante. A regra do nome está escrita, e é escolha da Lume: `lume explain reserved` diz que parâmetros `secret` e `secret_*` são segredo em qualquer função. O que pedimos é o resto: o segredo deixa de ser segredo ao passar por um registro ou um `let`, e o `lume explain C0009`, aonde o erro leva, não cita esse texto.
- **No LumeForge:** a chave que assina um webhook está na coluna `key`, e não `secret`, por causa disto. É só um nome, mas foi a linguagem que o escolheu; voltamos a ele quando houver resposta.
- **Pronto quando:** o desvio sobre um membro ou um `let` chamado `secret` é recusado como o do parâmetro, ou o `lume explain reserved` diz que não é; o `lume explain C0009` cita esse texto; e o erro sai na linha do desvio.

### 28. O programa errado do `lume explain T0001` não dá `T0001` — [#40](https://github.com/OmegaSoftDLL/LumeForge/issues/40)

- **Programa:** `study/y1.src`, copiado do `lume explain T0001`
- **Comando:** `lume build study/y1.src -o y1`, o que a própria explicação manda (entrega 2026.52.8, Windows e Linux)
- **Esperado:** `[T0001]`.
- **Aconteceu:** `[T0604]`. A troca de código é a issue 30; esta é a página que ficou para trás.
- **Como chegamos:** o LumeForge passou a ler o que o manual diz como afirmações, cada uma um programa. Dos programas errados dessas páginas rodamos 123, e este é o único que não dá o seu código. Os 24 exemplos da referência imprimem o que ela promete.
- **Por que importa:** a referência diz que um teste confere esses exemplos a cada entrega, e este passou.
- **Pronto quando:** o programa dá `T0001` com o comando que a página nomeia, e o teste da Lume falha quando um exemplo não dá o seu código.

### 29. `std/gc_proof` está na lista do manual como `[tested]` e nenhum programa consegue usá-lo — [#41](https://github.com/OmegaSoftDLL/LumeForge/issues/41)

- **Programa:** `study/y2.src` (`use std/gc_proof`)
- **Comando:** `lume check study/y2.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** OK, como em todos os outros módulos que o `lume manual ai` lista.
- **Aconteceu:** status 3, `lmod: module 'rt/rt_gcr' not found`: o módulo importa um arquivo que não vem na instalação.
- **Pronto quando:** o `lume check` diz OK, ou o módulo sai da lista de uma instalação que não consegue usá-lo.

### 30. A primeira conferência de um programa que usa `std/embed_c` ou `std/lkfront` passa de dois minutos — [#42](https://github.com/OmegaSoftDLL/LumeForge/issues/42)

- **Programa:** `study/y3.src` (duas linhas)
- **Comando:** `lume check study/y3.src` numa instalação que ainda não o conferiu (entrega 2026.52.8)
- **Esperado:** alguns segundos, como nos outros módulos, ou uma linha dizendo o que está sendo feito.
- **Aconteceu:** no Linux, 159 s na primeira vez (`std/lkfront`: 125 s; os dois ao mesmo tempo). No Windows ainda rodava aos 100 s, quando paramos, com oito conferências juntas. Com o resultado guardado, 4 s.
- **Por que importa:** numa máquina recém-instalada, o LumeForge ou qualquer CI chega ao limite de 120 s com um programa certo de duas linhas.
- **Pronto quando:** a primeira conferência termina em menos de 30 s, ou a entrega já vem com esse resultado guardado.

### 31. O `lume fuzz` não é guiado por uma corrente de `and` — [#43](https://github.com/OmegaSoftDLL/LumeForge/issues/43)

- **Programa:** `study/f1.src` (a mesma condição de seis bytes, em `and` e em `if`s aninhados)
- **Comando:** `lume fuzz study/f1.src --time=30 --seed=1 --max=4096` (e 2 e 3; entrega 2026.52.8, Windows)
- **Esperado:** as duas falham: é a mesma condição.
- **Aconteceu:** `fuzz_nested` falha em 2,4 a 8,0 s. `fuzz_chain` recebe `ok` depois de 20 milhões de execuções com cada semente, 62 milhões ao todo ("2 of 18 places ran"): as partes de um `and` não contam como lugares alcançados.
- **Correção nossa (29/12):** o programa antigo pedia três bytes, que 30 s acham por sorte (um em 16 milhões); o próprio LumeForge mostrou isso ao dar a lacuna por fechada.
- **Por que importa:** quase todo leitor de formato confere os primeiros bytes com uma corrente de `and`; o que vem depois dela é dado como `ok` sem ter rodado.
- **O que não fazemos:** não reescrevemos condições como `if`s aninhados para agradar a ferramenta.
- **Pronto quando:** `fuzz_chain` falha como `fuzz_nested`, ou a resposta diz que um lugar não foi alcançado por causa de uma condição com várias partes.

### 32. `lume certify` não confere uma lei provada quando a função pergunta `a or b` de dois `bool` — [#44](https://github.com/OmegaSoftDLL/LumeForge/issues/44)

- **Programa:** `study/l3.src` (três linhas)
- **Comando:** `lume prove study/l3.src` e `lume certify study/l3.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** o que o `prove` prova, o `certify` confere.
- **Aconteceu:** `prove`: 1 provada. `certify`: status 3, `the kernel of the certificate did not check the term`. Com `and` é igual; com um só `bool`, ou com um `if` depois do outro, confere. É da família da issue 26, respondida na 2026.52.6; esta forma ficou de fora.
- **O que não fazemos:** não escrevemos a condição de outro jeito para o núcleo aceitar. A lei saiu do `core/rules.src` e espera aqui; o contrato e o teste da função ficam.
- **Pronto quando:** `lume certify study/l3.src` termina com status 0, e o mesmo arquivo com `and` também.

### 33. `std/deflate`: `gunzip_str_max` para o programa com dados ruins ou grandes demais, e a ajuda diz que não — [#45](https://github.com/OmegaSoftDLL/LumeForge/issues/45)

- **Programa:** `study/g1.src`
- **Comando:** `lume run study/g1.src`; `lume explain gunzip_str_max` (entrega 2026.52.8, Windows)
- **Esperado:** o que a ajuda diz: `the result is ok 0, err "output larger than the limit"`.
- **Aconteceu:** ela devolve um texto, não um registro, e para o programa: `gunzip: output larger than the limit`. A irmã `gunzip_max`, sobre um buffer, responde como escrito.
- **Como chegamos:** uma campanha de fuzz nos leitores da biblioteca. Os outros (json, csv, yaml, xml, base64, base32, hex, datas, endereços, UTF-8, padrões) cumpriram o que prometem em todas as execuções.
- **No LumeForge:** usamos `gunzip_max` desde o começo.
- **Pronto quando:** a função responde como a ajuda diz, ou a ajuda diz que ela para o programa e aponta `gunzip_max`.

### 34. `std/hash`: SHA-384, SHA-512 e SHA-3 são recusados nos alvos WebAssembly, e SHA-256 não — [#46](https://github.com/OmegaSoftDLL/LumeForge/issues/46)

- **Programa:** `study/w2.src`
- **Comando:** `lume build --target wasm32-wasi study/w2.src -o w2.wasm` (igual com `wasm32-web-dom`; entrega 2026.52.8, Windows)
- **Esperado:** o módulo compila, como com `sha256`: um resumo é conta sobre bytes e não precisa do sistema.
- **Aconteceu:** `[T0902]: 'crypto_sha2' is not available in a WebAssembly module`; no SHA-3, `'crypto_shake'`.
- **O que compila nos dois alvos:** `sha256`, `md5`, `crc32`, AES-256-GCM, ChaCha20-Poly1305, X25519 e Ed25519 (que usa SHA-512 por dentro).
- **Pronto quando:** as duas rotinas têm forma para WebAssembly, ou a ajuda de `hash` diz quais resumos faltam nesses alvos.

### 35. `std/lcrypto_tls`: sem bytes aleatórios em `wasm32-wasi`, embora o WASI tenha `random_get` — [#48](https://github.com/OmegaSoftDLL/LumeForge/issues/48)

- **Programa:** `study/w3.src`
- **Comando:** `lume build --target wasm32-wasi study/w3.src -o w3.wasm`, e o módulo rodado por `wasi_run`
- **Esperado:** `1`, como no programa nativo e em `wasm32-web-dom`.
- **Aconteceu:** `0`. `session_key()` para com `session: the system gives no random bytes`; a construção não diz nada.
- **Como chegamos:** os 137 exemplos da instalação rodados em nativo e em WebAssembly; 127 dão a mesma resposta.
- **Pronto quando:** `w3.src` escreve `1` nesse alvo.

### 36. `lume build`: um arquivo dentro da instalação é montado com os módulos inteiros — [#49](https://github.com/OmegaSoftDLL/LumeForge/issues/49)

- **Programa:** `examples/apps/saas/keys.src` da instalação, e uma cópia dele em outra pasta
- **Aconteceu:** no lugar original a fonte montada tem 1.221.311 bytes, o programa 373.248, e o alvo WebAssembly é recusado (`[T0902]: 'os_pipe_new'`). A cópia tem 343.431 e 304.128 bytes, e compila.
- **Pronto quando:** os dois dão o mesmo.

### 37. `std/confine` no Windows: uma caixa que não foi fechada deixa sua linha na lista de acesso da pasta, para sempre — [#50](https://github.com/OmegaSoftDLL/LumeForge/issues/50)

- **Programa:** `study/b3.src`
- **Aconteceu:** numa pasta de teste: 0 linhas antes, 0 depois de fechar, 1 quando o dono termina antes, 2 na segunda vez. A instalação da Lume nesta máquina tem 27.
- **O custo ao lado:** a linha é escrita em cada arquivo da pasta e retirada no fim. Com a instalação (10.268 arquivos) em `read`, três caixas levam de 31 a 37 s; sem `read`, 14 s.
- **No LumeForge:** o corredor só dá a pasta quando a caixa não alcança a Lume sem ela (`runner/given.src`), que é o uso previsto da instalação compartilhada.
- **Pronto quando:** as linhas de caixas que não existem mais são retiradas, e a ajuda de `read` diz o custo.

### 38. `lume --version` dentro de uma caixa omite a entrega, com status 0 — [#51](https://github.com/OmegaSoftDLL/LumeForge/issues/51)

- **Aconteceu:** só sai `lume 1.3.0 (edition 2026)`. `DELIVERY.txt` e `VERSION.sha256` não são compartilhados com as caixas, e nada avisa.
- **Pronto quando:** os dois arquivos são compartilhados, ou a resposta diz que não pôde ler a entrega.

### 39. `std/confine`: o `status` é o código do programa vezes 256, e a ajuda não diz — [#47](https://github.com/OmegaSoftDLL/LumeForge/issues/47)

- **Programa:** `study/g2.src`
- **Aconteceu:** um programa que termina com 3 é contado como `status 768`.
- **Pronto quando:** a ajuda diz o que `status` guarda, ou há um campo só para o código.

### 40. `lume new client`: o cliente gerado não serve numa página (`wasm32-web-dom`) — [#52](https://github.com/OmegaSoftDLL/LumeForge/issues/52)

- **O que vimos (rodamos, `study/w4.src`).** `lume check` diz OK; `lume build study/w4.src --target wasm32-web-dom -o site/` responde `[T0902]: 'epoll_create_fd' is not available in a WebAssembly module`, chamado em `dns.src:99` e `tls.src:678`. O `std/apiclient` usa o `std/http`, que abre soquete próprio; numa página o caminho é `web_fetch`, que responde depois, com uma mensagem.
- **Por que importa aqui.** `web/play.src` escreve à mão o que o gerador já sabe. Um erro nosso foi desse tipo: cabeçalhos em `[["Content-Type", "..."]]` onde `web_fetch` pede `[{key, val}]`. O `lume check` aceitou e a página parou ao apertar o botão (comentado também na [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34)).
- **O que pedimos.** (1) `lume new client ... --target web`: cada função recebe também `fn(T ! ApiError) => msg` e dá um comando para `web_do`; ou (2) os tipos e a leitura num arquivo e as chamadas em outro, para a página usar a primeira metade.
- **Pronto quando:** `study/w4.src`, ou a sua forma com mensagem, compila para `wasm32-web-dom` e mostra o nome vindo do serviço.

### 41. `lume prove`: uma promessa falsa para todo texto fica sem decisão, embora a promessa contrária seja provada — [#53](https://github.com/OmegaSoftDLL/LumeForge/issues/53)

- **O que vimos (rodamos, `study/v2.src`).** `fn vx_text(s: str) -> int` com `ensures result > 4` e corpo que só dá 0 ou 1: `runtime_checked`, sem contraexemplo, status 0. Com `result <= 4` o mesmo provador diz `proven`. A mesma função sobre `int` é recusada com V0001 e `n = 0`.
- **De onde veio.** Negamos, um por vez, os 19 contratos de `core/rules.src` e dos exemplos de `lume explain`: 12 recusados com V0001, **nenhum dado como provado**, 7 sem decisão (2 sobre texto, 5 sobre registro com `@model`, exemplos V0020 a V0024).
- **Por que importa aqui.** Um caso com o comando `prove` passa mesmo quando um contrato deixou de ser provado. Criamos o comando `proven` (`lume prove --strict`), que não deixa passar; falta a recusa com o exemplo.
- **Pronto quando:** `lume prove study/v2.src` diz `refuted` com um texto que mostra o erro, e o mesmo vale para os cinco `.fixed.src` com a promessa negada.

### 42. Passkey nova: o que `web_passkey_create` entrega não é o que `webauthn_verify_registration` recebe — [#54](https://github.com/OmegaSoftDLL/LumeForge/issues/54)

- **Programa:** `study/z1.src` (`lume run study/z1.src`), entrega 2026.52.8, Windows e Linux
- **Esperado:** o manual diz de `web_passkey_create` que "`std/webauthn` checks them on the server".
- **Aconteceu:** a página entrega `response.attestationObject`, um mapa em CBOR; a função do servidor pede os dados do autenticador, que são um campo (`authData`) desse mapa, e responde "malformed authenticator data". Com o campo tirado de dentro, responde ok.
- **O que existe:** `cbor_decode`, mas em `std/ctap`, o módulo das chaves USB; `lume manual ai for cbor` não acha nada. O LumeForge usa essa função, que é pública e de um módulo `tested`.
- **Pedido:** uma função de `std/webauthn` que receba o que o navegador entrega, ou `web_passkey_create` entregando os dados do autenticador; e a palavra `cbor` no manual.
- **Pronto quando:** a resposta de `web_passkey_create` vai direto a uma função de `std/webauthn`, e um exemplo das duas metades roda na bateria da Lume.

### 43. Uma página de `std/web` não tem teste — [#55](https://github.com/OmegaSoftDLL/LumeForge/issues/55)

- **Programa:** `study/z2.src`; **comando:** `lume test --target=wasm32-web-dom study/z2.src` (entrega 2026.52.8, Windows)
- **Esperado:** `lume help --all` diz "the tests in a browser of this machine".
- **Aconteceu:** roda em Node (`navigator.userAgent` é `Node.js/26`, como o `lume manual web` diz) e para em `document is not defined`, status 70. O `scripts/web_selftest.src`, que a Lume usa nas próprias páginas, não vem na instalação.
- **Pedido:** o teste num navegador de verdade; ou, para `std/web`, o que o `std/uikit` tem (`ui_test`, `ui_press`, `ui_said`); ou o `web_selftest.src` como biblioteca. E a ajuda e o manual dizendo o mesmo.
- **Pronto quando:** `lume test --target=wasm32-web-dom study/z2.src` passa, e um teste aperta o botão e lê `n 1`.

### 44. Uma `cell[T]` passa por `T`, e `T` por `cell[T]` — [#56](https://github.com/OmegaSoftDLL/LumeForge/issues/56)

- **Programa:** `study/z3.src`; **comando:** `lume check study/z3.src` e `lume run study/z3.src` (entrega 2026.52.8, Windows e Linux)
- **Esperado:** três erros de tipo: `6` onde se pede `cell[int]`, uma `cell[int]` como resposta de uma função `-> int`, e uma `cell[int]` onde se pede `int`.
- **Aconteceu:** `OK`. O programa escreve `6`, depois `<opaque>`, e para com status 3 (`arithmetic needs integers`). `lume check --undecided` diz `0 undecided`.
- **O que mais vimos:** o mesmo com `str`, `bool` e registros, e sem tipo nenhum escrito (`print c + 1`). A conferência conhece o tipo: com `-> str` ela recusa e diz `returns cell[int]`. Com `[int]` e com `atomic[int]` no lugar da célula, recusa certo.
- **Por que importa aqui.** Apareceu num teste nosso, que comparava com um número o que `c.set(v)` devolve. Esquecer o `.get()` é o erro comum com células, e é justamente o que passa.
- **Pronto quando:** `lume check study/z3.src` recusa as três chamadas, cada uma na sua linha.

### Conferido na entrega 2026.52.2 (27/12/2026)

Rodamos de novo os programas das issues que nos bloqueiam: [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) (`lume check` dentro do confinamento: `native bundling cannot copy source`), [#12](https://github.com/OmegaSoftDLL/LumeForge/issues/12) e [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15) deram o mesmo resultado da 2026.52.1. A suíte do LumeForge passa inteira na 2026.52.2.

### Conferido na entrega 2026.52.3 (c5fcb932), 27/12/2026, Windows e Linux

| Issue | Na 2026.52.3 | O que rodamos |
|---|---|---|
| [#12](https://github.com/OmegaSoftDLL/LumeForge/issues/12) | **Resolvida** | `lume certify study/v1_user.src`: `rank` é `proven`, selo `Lume Verified`. No produto, `lume certify store/store.src` mostra `core_role_rank` `proven`. |
| [#8](https://github.com/OmegaSoftDLL/LumeForge/issues/8) | **Resolvida** | `lume explain persist_change` diz o que são `t` e `body` e o que volta; `lume manual ai for database` lista `persist` e `kv`. |
| [#14](https://github.com/OmegaSoftDLL/LumeForge/issues/14) | **Resolvida** | A ajuda do `lume fmt` diz que o arquivo é reescrito no lugar; a falha de formato do `lume verify` traz o comando `lume fmt ARQUIVO`. |
| [#13](https://github.com/OmegaSoftDLL/LumeForge/issues/13) | **Em parte** | Agora há um aviso claro ("the exit status says nothing about them"), mas o status segue 0 com os juízes sem rodar, no Windows e no Linux; `--outside required` responde `native certify cannot read required`. O "pronto quando" (distinguir só pelo status) não foi atingido. |
| [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15) | Igual | `lume prove study/l1.src`, também numa cópia nova do arquivo: `before_its_time_is_kept` segue `runtime_checked`, sem contraexemplo. |
| [#16](https://github.com/OmegaSoftDLL/LumeForge/issues/16) | Igual | `lume prove study/l2.src`: a lei com `bool` segue `runtime_checked`. |
| [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) | Igual no nosso programa | `study/e1.src` nos dois sistemas: `lume check` e `lume run` dentro do confinamento respondem `native bundling cannot copy source`. |
| [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2), [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) | Iguais | `study/wrong3.src` passa no `lume check`; `lume build` dá `T0001` onde `lume check` dá `T2001`. |

A suíte do LumeForge (17 arquivos, 33 testes) passa inteira na 2026.52.3.

### Conferido na entrega 2026.52.4 (6a89dc4c), 27/12/2026, Windows e Linux

| Issue | Na 2026.52.4 | O que rodamos |
|---|---|---|
| [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) | **Resolvida** | `study/e2.src`: `confine_run_in(box, lume, ["check", arquivo], "", {confine_limits(60000) with read: [instalação]})` responde `OK` e `lume test` responde `1 passed`, no Windows (`C:\Lume`) e no Linux, com a instalação só para leitura. Sem a instalação liberada para leitura o erro agora é `lcaas status 32512`. **Destrava o executor confinado e a fase 5.** |
| [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15) | **Resolvida no provador**; a lei segue fora | `lume prove study/l1.src`: 2 de 2 provadas (o "pronto quando" da issue). Mas `lume certify study/l1.src` responde `unverified`, status 3: o termo de prova da lei não é conferido ([#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26)). |
| [#16](https://github.com/OmegaSoftDLL/LumeForge/issues/16) | **Resolvida no provador**; as leis seguem fora | `lume prove study/l2.src`: 2 de 2 provadas. Com as três leis de volta, `lume prove core/rules.src` deu 24 de 24 e `lume verify core/rules.src` reprovou no `certify` ([#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26)); foram retiradas de novo. |
| [#13](https://github.com/OmegaSoftDLL/LumeForge/issues/13) | **Resolvida** (visto só na conferência da 52.5) | `lume certify --outside=required` termina com status 3 quando os juízes não rodam; sem a palavra, status 0 como antes. |
| [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17) | Igual | `lume build --cert study/c1.src`: as duas leis da `std/deflate` não provadas, status 3. |
| [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2), [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) | Iguais | `study/wrong3.src` passa no `lume check`; `T2001` no check, `T0001` no run. |
| [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18) a [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) | Iguais | `study/r1.src` (22 letras: 21,7 s), `b1.src`, `h1.src`, `up/`; `lume manual ai for stdin | mcp | failure | try` sem linha; `lume explain re_check | httpd_openapi` sem resposta. Abertas hoje, depois do corte desta entrega. |
### Conferido na entrega 2026.52.5 (ea7f1f6c), 27/12/2026, Windows e Linux

| Issue | Na 2026.52.5 | O que rodamos |
|---|---|---|
| [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) | **Resolvida** (desde a 52.4) | `study/e2.src` de novo; e o executor do LumeForge roda `check`, `test`, `build` e `run` de um caso dentro da caixa, nos dois sistemas. |
| [#13](https://github.com/OmegaSoftDLL/LumeForge/issues/13) | **Resolvida** (desde a 52.4; não tínhamos visto a palavra nova) | `lume certify --outside=required core/rules.src` sem Lean: status 3 e a frase dizendo que os juízes não rodaram. |
| [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18) | **Resolvida** | `std/mcp` (`mcp_tool`, `mcp_server`, `mcp_handle`, `mcp_serve_stdio`, `mcp_http`); `lume manual ai for stdin` e `for mcp` têm linha. |
| [#20](https://github.com/OmegaSoftDLL/LumeForge/issues/20) | **Resolvida** | `std/failure` (`failure_take`, `failure_message`); `lume manual ai for try` acha. |
| [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19) | **Em parte** | `re_check` e `re_search_max` chegaram; o motor segue com retrocesso (tabela no item 6). |
| [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17), [#21](https://github.com/OmegaSoftDLL/LumeForge/issues/21), [#22](https://github.com/OmegaSoftDLL/LumeForge/issues/22) | Iguais | `study/c1.src` e `c2.src` (status 3), `p3.src` (3 de 7 sem motivo), `b1.src` e `b2.src`. Exemplos novos nos itens 4, 8 e 9. |
| [#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26) | Igual | `lume certify study/l1.src` e `l2.src`: `unverified`, status 3. As três leis seguem fora do `core/rules.src`. |
| [#23](https://github.com/OmegaSoftDLL/LumeForge/issues/23), [#24](https://github.com/OmegaSoftDLL/LumeForge/issues/24), [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) | Iguais | `lume explain httpd_openapi` sem resposta; `study/h1.src` ainda tenta `127.0.0.1`; `study/up/proj` ainda imprime 1. |
| [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2), [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) | Iguais | `study/wrong3.src` passa no `lume check`. |
| [#27](https://github.com/OmegaSoftDLL/LumeForge/issues/27) | Aberta hoje | `study/e5.src`: `write:` recusado no Windows. |
| [#28](https://github.com/OmegaSoftDLL/LumeForge/issues/28) | Aberta hoje | `study/n1.src`: erro de nome apontado num arquivo da instalação. |
### Conferido na entrega 2026.52.6 (58d70d2b), 28/12/2026, Windows e Linux

| Issue | Na 2026.52.6 | O que rodamos |
|---|---|---|
| [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15), [#16](https://github.com/OmegaSoftDLL/LumeForge/issues/16), [#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26) | **Resolvidas** | `lume certify study/l1.src` e `l2.src`: verificados. As três leis voltaram ao `core/rules.src`: `lume prove` 24 de 24 e `lume verify` passa, nos dois sistemas. |
| [#21](https://github.com/OmegaSoftDLL/LumeForge/issues/21) | **Resolvida** | `lume prove --json study/p3.src`: 5 de 7 provadas, e as duas restantes trazem `"why"` (indução sobre número inteiro; lei sobre texto). |
| [#23](https://github.com/OmegaSoftDLL/LumeForge/issues/23) | **Resolvida** | `lume explain httpd_openapi`: `httpd_openapi(app, title, version)` e `httpd_json_route`. O LumeForge ainda não adotou (a descrição é escrita em `openapi/openapi.src`). |
| [#24](https://github.com/OmegaSoftDLL/LumeForge/issues/24) | **Resolvida** | `study/h2.src`: com `"https+public"` são recusados antes de qualquer conexão `127.0.0.1`, `localhost`, `::1`, `10/8`, `172.16/12`, `192.168/16`, `169.254.169.254`, `100.64/10`, `0.0.0.0`, `::ffff:127.0.0.1`, `fd00::1`, `fe80::1`. As formas `2130706433`, `0x7f.0.0.1`, `0177.0.0.1` e `127.1` não chegam a um ouvinte local (conferido com um ouvinte de verdade). Os webhooks deixam de estar bloqueados. |
| [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) | **Resolvida** | `study/up/proj`: aviso `W0021` com o caminho e a ordem de busca. |
| [#28](https://github.com/OmegaSoftDLL/LumeForge/issues/28) | **Resolvida** | `lume check study/n1.src`: `study/n1.src:4:26: R0200`. |
| [#27](https://github.com/OmegaSoftDLL/LumeForge/issues/27) | **Respondida**; resta a [#31](https://github.com/OmegaSoftDLL/LumeForge/issues/31) | `study/e5.src`: a pasta em `write:` é concedida no Windows. A última linha ainda difere do Linux; `study/e6.src` isola o caso (item 18). |
| [#22](https://github.com/OmegaSoftDLL/LumeForge/issues/22) | **Por opção** | `[check] braces = "error"` no `lume.toml` e `LUME_W0006=error`: `study/b1.src` é recusado (status 3). Sem a opção, igual. |
| [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2) | **Resolvida** | `study/wrong3.src` é recusado no `lume check` (`T0604`, na linha da chamada); `[check] typed = "all"` recusa parâmetro sem tipo (`T0617`). |
| [#5](https://github.com/OmegaSoftDLL/LumeForge/issues/5) | **Resolvida** (a mensagem) | `fn show(x) = print ".."`: "`print` is a statement, not a value", com a dica de escrever o corpo em bloco. |
| [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19) | **Em parte** | `re_check("a{2,1}")` agora responde uma mensagem. O motor segue com retrocesso: `r2 slow K 22` leva 20,8 s (K=1), 33,6 s (K=3), 42,1 s (K=4), 20,1 s (K=5). |
| [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17), [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3), [#29](https://github.com/OmegaSoftDLL/LumeForge/issues/29) | Iguais | `study/c1.src` e `c2.src` (status 3, as duas leis de `std/deflate`); `T2001` no `check` e `T0001` no `build`; `study/k1.src` (`cannot write t.tbl.lock` na caixa, no Windows). |
| [#30](https://github.com/OmegaSoftDLL/LumeForge/issues/30) | Aberta hoje | `study/t1.src`: `T0604` no lugar de `T2001` com o tipo escrito (item 17). Quebrou um teste nosso sem aviso no `what-may-break.md`. |
| [#31](https://github.com/OmegaSoftDLL/LumeForge/issues/31) | Aberta hoje | `study/e6.src`: no Windows a concessão de `write:` dura a caixa, não a execução (item 18). |
| [#32](https://github.com/OmegaSoftDLL/LumeForge/issues/32) | Aberta hoje | `study/o1.src`, `o2.src`, `o3.src`: uma função com 8 `push` leva 12 s numa passagem do `check`; com 16 sob `if` a ferramenta é morta aos 120 s (item 19). |
| [#33](https://github.com/OmegaSoftDLL/LumeForge/issues/33) | Aberta hoje | `study/d1.src`: o `httpd_openapi` não descreve listas, formulários, 201, nomes, rotas de fora nem a assinatura (item 20). |
| [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34) | Aberta hoje | `study/typed/`: com `typed = "public"` o cliente do `lume new client` é recusado, e a biblioteca não nomeia o pedido, a tabela nem o valor JSON (item 21). |
| [#35](https://github.com/OmegaSoftDLL/LumeForge/issues/35) | Aberta hoje | `study/u1.src`: um nome de tipo não declarado (`Persn`) passa no `check`; a função aceita qualquer registro e o resultado `str` imprime 7 (item 22). |

### Conferido na entrega 2026.52.8 (8044764f), 28/12/2026, Windows e Linux

| Issue | Na 2026.52.8 | O que rodamos |
|---|---|---|
| [#29](https://github.com/OmegaSoftDLL/LumeForge/issues/29) | **Resolvida** (2026.52.7) | `study/k1.src` no Windows: `in the box: ok=1 status=0 out=[open 1 [] change 1 [] plain file 1]`. A tabela do `std/persist` abre e muda dentro da caixa. |
| [#30](https://github.com/OmegaSoftDLL/LumeForge/issues/30) | Melhorou | `lume check study/t1.src` dá agora as duas linhas, T0604 e T2001. O conserto sugerido pela T0604 ainda pede "write the type of the parameter", que já está escrito; `lume run` mostra só a T0604. |
| [#31](https://github.com/OmegaSoftDLL/LumeForge/issues/31) | Igual | `study/e6.src` no Windows: a primeira linha ainda é 1 (a pasta dada em `write:` segue gravável pela caixa depois da execução). |
| [#32](https://github.com/OmegaSoftDLL/LumeForge/issues/32) | Igual | `study/o1.src`: 13,1 s na passagem "one owner that changes a buffer"; `o3.src`: 29 ms; `lume check study/o2.src` morto aos 120 s. |
| [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17) | Igual | `lume build --cert study/c2.src`: status 3, as mesmas duas leis do `std/deflate`. |
| [#19](https://github.com/OmegaSoftDLL/LumeForge/issues/19) | Igual | `study/r2.src`, padrão `(a+)+$`: 0,9 s, 3,4 s e 13,3 s para 18, 20 e 22 letras. |
| [#33](https://github.com/OmegaSoftDLL/LumeForge/issues/33), [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34), [#35](https://github.com/OmegaSoftDLL/LumeForge/issues/35) | Iguais | abertas no mesmo dia: `study/d1.src`, `study/typed/` e `study/u1.src` dão o mesmo. |
| [#36](https://github.com/OmegaSoftDLL/LumeForge/issues/36) | Aberta hoje | `study/m1.src`, `m2.src`: erro de tipo apontado numa linha da biblioteca e na declaração do tipo (item 23). |
| [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) | Igual | Um texto dado a `fn same(x: int) -> int = x`: T2001 no `lume check`, T0001 no `lume build`. |
| [#4](https://github.com/OmegaSoftDLL/LumeForge/issues/4) | Igual | Um erro de nome e um de tipo no mesmo arquivo: o `lume check --json` dá só o de nome (R0200). |
| [#11](https://github.com/OmegaSoftDLL/LumeForge/issues/11) | Igual | `match` com o alvo `lumb`: `[T0900] construct 'match' is outside the native target fragment`. |
| [#7](https://github.com/OmegaSoftDLL/LumeForge/issues/7) | Medida | A 1.3.0 pública roda à mão, mas dentro da caixa responde `native bundling cannot copy source`; o seu `lume --version` não diz a entrega. |
| [#37](https://github.com/OmegaSoftDLL/LumeForge/issues/37), [#38](https://github.com/OmegaSoftDLL/LumeForge/issues/38), [#39](https://github.com/OmegaSoftDLL/LumeForge/issues/39) | Abertas hoje | `study/x2.src`, `x3.src` e `x1.src` (itens 25, 26 e 27). |

## Observações da fase de estudo (27/12/2026)

Rodamos programas pequenos (pasta `study/`) antes de escrever o LumeForge. Cada observação tem a sua issue:

| Observação | Issue |
|---|---|
| 1 | [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) |
| 2 | [#7](https://github.com/OmegaSoftDLL/LumeForge/issues/7) |
| 3 | [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) |
| 4 | [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2) |
| 5 | [#4](https://github.com/OmegaSoftDLL/LumeForge/issues/4) |
| 6 | [#11](https://github.com/OmegaSoftDLL/LumeForge/issues/11) |
| 7 | [#8](https://github.com/OmegaSoftDLL/LumeForge/issues/8) |
| 8 | [#9](https://github.com/OmegaSoftDLL/LumeForge/issues/9) |
| 9 | não é problema: registra que uma nota antiga não se confirmou |
| 10 | [#13](https://github.com/OmegaSoftDLL/LumeForge/issues/13) |
| 11 | [#14](https://github.com/OmegaSoftDLL/LumeForge/issues/14) |

1. **`lume` não roda dentro de `std/confine`.** `confine_run_in(box, lume, ["check", arquivo], "", limites)` responde `native bundling cannot copy source`, no Windows e no Linux, porque o compilador grava o cache dentro da própria instalação (`build/cache`, `build/driver-cache`). No Linux funciona dando ao programa uma cópia só dele da instalação (241 MB), com `read` na cópia e `write` na pasta `build` dela. No Windows `std/confine` recusa `read` e `write`, então não há caminho. O que ajudaria: uma variável que aponte o cache para outra pasta (por exemplo a pasta da caixa), ou `read`/`write` no Windows. Programa: `study/e1.src`.
2. **`lume channel add 1.2.0 --from=PASTA` recusa a versão pública 1.2.0**, porque o `what-may-break.md` dela não tem a seção `## 1.2.0`. As versões anteriores à regra não entram como canal; rodam só da própria pasta.
3. **O mesmo erro tem dois códigos:** `fn half(x: int) -> int = x / 2` com `half("ten")` é `T2001` no `lume check` e `[T0001]` no `lume build`. Programa: `study/wrong2.src`.
4. **Sem tipo escrito, o erro passa:** `fn half(x) = x / 2` com `half("ten")` dá `OK` no `lume check` e para em execução com "arithmetic needs integers". É a pendência D1 do LumeScada num programa de duas linhas. Programa: `study/wrong3.src`.
5. **`lume check --json` mostra só a primeira fase que falha:** com um erro de nome e um erro de tipo no mesmo arquivo, só o de nome aparece em `diagnostics`.
6. **O alvo `lumb` recusa `match`** (`[T0900]`), então a comparação entre alvos com ele vale só para programas simples. Programa: `study/tg.src`.
7. **`std/persist` não tem texto no `lume explain` nem no `lume manual ai persist`** além dos nomes das funções; o uso está só no cabeçalho de `compiler/stage1/persist.src`. `lume manual ai for database` não o lista.
8. **`std/persist` é lento em mudanças avulsas com vários programas:** 4 programas fazendo 300 mudanças de uma linha cada levaram 37 s (cerca de 31 ms por mudança, Windows). O resultado é exato (1200). Programa: `study/p2.src`.
9. `lume help --json` e `lume <comando> --help` responderam no Windows nesta entrega; a nota que dizia depender do driver de Linux não se confirmou aqui.
10. **`lume certify --outside` termina com status 0 quando os juízes não rodaram** (sem Lean): só o campo `outside.ran` do JSON diz. Aberta na dúvida; pode ser escolha da Lume.
11. **`lume fmt ARQUIVO` grava por cima do arquivo e a ajuda não diz**; `lume verify` falha com "not canonically formatted" sem dizer o comando que conserta. Aberta na dúvida.
## Pedidos de desenho: onde a Lume vai custar ao LumeForge (27/12/2026)

Sete pontos que pesam no projeto inteiro, não num programa só. Cada um diz o que vimos, quem viu (nós, rodando; ou o LumeScada, no arquivo de lacunas dele), o que pedimos e quando consideramos pronto. Os programas citados estão em `study/`.

| Pedido | Issue |
|---|---|
| P1 nomes | [#10](https://github.com/OmegaSoftDLL/LumeForge/issues/10) |
| P2 tipos | [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2) |
| P3 dialeto | [#5](https://github.com/OmegaSoftDLL/LumeForge/issues/5) (a mensagem, respondida na 2026.52.6), [#32](https://github.com/OmegaSoftDLL/LumeForge/issues/32) (o tempo de compilação com `push`, item 19) |
| P4 entregas | [#6](https://github.com/OmegaSoftDLL/LumeForge/issues/6), [#7](https://github.com/OmegaSoftDLL/LumeForge/issues/7) |
| P5 documentação | [#8](https://github.com/OmegaSoftDLL/LumeForge/issues/8) |
| P6 escala | [#9](https://github.com/OmegaSoftDLL/LumeForge/issues/9) |
| P7 confinamento | [#1](https://github.com/OmegaSoftDLL/LumeForge/issues/1) |

### P1. Resolução de nomes: um nome num módulo muda o sentido de código em outro

- **O que vimos.** Não rodamos um caso nosso ainda. O LumeScada registrou a família inteira: um campo `get` num registro quebra o `.get(..)` dos mapas do programa todo, uma função livre `listen` toma o lugar do método de um `trait`, construtores de `enum` num espaço só, duas `pub fn` de mesmo nome em módulos visíveis (itens 26, 33, 42, 48, 49 e pendência D2 dele).
- **Por que importa aqui.** O LumeForge terá cerca de 35 módulos com fronteiras fixas. Sem isolamento de nomes, cada módulo novo pode quebrar outro que não o conhece, e o erro aponta para um terceiro arquivo.
- **O que pedimos.** O mesmo que a D2: uma regra escrita de resolução, com ordem fixa; campos, métodos, funções livres e construtores em espaços separados; nenhum nome de um módulo alcança outro sem `use`. E um aviso do compilador quando uma declaração nova passa a esconder um nome que outro módulo usa.
- **Pronto quando:** a regra está na documentação e um teste da Lume mostra que declarar `get`, `set`, `listen` ou um construtor repetido num módulo não muda o que outro módulo compila ou faz.

### P2. Buracos de tipo: sem tipo escrito, o erro só aparece em execução

- **O que vimos (rodamos).** `fn half(x) = x / 2` com `half("ten")` dá `OK` no `lume check` e para em execução com "arithmetic needs integers" (`study/wrong3.src`). Com `x: int` é recusado (`study/wrong2.src`). O LumeScada relata o mesmo em partes da biblioteca que são `any` (D1).
- **Por que importa aqui.** O LumeForge promete evidência confiável; o próprio serviço não pode cair em execução por um erro que o compilador viu passar. E a nota de solidez (F10) vai contar exatamente estes casos.
- **O que pedimos.** (1) `lume check --no-any`, ou equivalente, que recuse parâmetro sem tipo e `any` em assinatura pública, ligável por projeto no `lume.toml`. (2) Inferir o tipo do parâmetro pelo uso quando ele é único (`x / 2` pede número) e recusar a chamada com texto. (3) Tipar `std/json`, `std/httpd`, `std/session` e `std/persist`, que são a base de um serviço.
- **Pronto quando:** `study/wrong3.src` é recusado no `lume check` com a linha da chamada, e um projeto consegue exigir zero `any` nas próprias assinaturas.
- **Respondido na 2026.52.6, em parte:** `study/wrong3.src` é recusado (T0604) e `[check] typed` existe. Falta o pedido (3), os tipos da biblioteca: issue [#34](https://github.com/OmegaSoftDLL/LumeForge/issues/34), item 21.

### P3. O dialeto é estreito: o código é moldado pelo compilador

- **O que vimos.** Rodamos: `fn show(what, r) = print ".."` não compila (`[P0003]`), a função precisa de bloco. Do LumeScada (itens 23, 29, 30 dele): cerca de dez `?` por função antes de o tempo de compilação dobrar a cada um; `push` em vários laços de uma função torna a compilação lenta.
- **Por que importa aqui.** Funções de rota e de armazenamento têm muitas chamadas que podem falhar; parti-las por causa do compilador espalha a lógica.
- **O que pedimos.** (1) Tempo de compilação que cresce com o tamanho da função, não com o número de `?` ou de `push`. (2) `print` aceito como corpo de função de uma linha, ou uma mensagem que diga isso em vez de "a new statement starts in the middle of line". (3) Uma página do manual com os limites práticos conhecidos, mantida a cada entrega.
- **Pronto quando:** uma função com 30 `?` e uma com `push` em cinco laços compilam em tempo proporcional às de 10 e de um laço.

### P4. A linguagem muda rápido: uma entrega chega no meio do trabalho

- **O que vimos (rodamos).** A 2026.52.1 foi instalada em `C:\Lume` enquanto rodávamos o estudo; por alguns minutos o comando `lume` não existiu, e a pasta antiga ficou como `C:\Lume.old33`. O LumeScada relata uma entrega que impediu o gateway de compilar (item 48 dele) e três regressões entre a 34 e a 35 (D4).
- **Por que importa aqui.** O LumeForge existe para medir isso, mas também é construído sobre a Lume: precisa escolher quando troca de entrega.
- **O que pedimos.** (1) Instalação que não deixa o comando ausente: a nova entra ao lado e a troca é um passo só. (2) `lume channel add` aceitar as versões públicas antigas (hoje recusa a 1.2.0 por faltar a seção no `what-may-break.md`). (3) As entregas intermediárias (2026.51.34, 35 ...) publicadas para baixar, não só as versões 1.x, para que se possa comparar duas quaisquer. (4) A suíte de regressão da D4, que o LumeForge se propõe a rodar.
- **Pronto quando:** uma instalação nova não interrompe um `lume test` em andamento, e duas entregas quaisquer podem ser instaladas lado a lado a partir de arquivos publicados.

### P5. Documentação desigual: o uso de um módulo está só na fonte

- **O que vimos (rodamos).** `lume explain persist_table` e `lume manual ai persist` mostram só os nomes das funções. O que cada uma recebe e responde está no cabeçalho de `compiler/stage1/persist.src`. `lume manual ai for database` não lista `std/persist` nem `std/kv`. O mesmo vale para `std/confine` e `std/wasmrun`: aprendemos pelos cabeçalhos.
- **Por que importa aqui.** A regra da Lume é "pergunte ao `lume` instalado". Para estes módulos ele não responde, e uma IA que siga a regra conclui que não existe banco sem servidor.
- **O que pedimos.** (1) `lume manual ai <módulo>` e `lume explain <função>` mostrarem o texto do cabeçalho do módulo e a linha de cada função. (2) `lume manual ai for database` (e `for storage`, `for table`) listar `persist` e `kv`. (3) Um exemplo executado pela bateria para cada módulo `tested`.
- **Pronto quando:** `lume explain persist_change` diz o que são `t` e `body` e o que volta, sem abrir a fonte.

### P6. Limites de escala que decidem a arquitetura

- **O que vimos (rodamos, `study/p1.src`, `study/p2.src`).** `std/persist` guarda a tabela inteira na memória: abrir 100.000 linhas leva cerca de 1 s. Quatro programas fazendo mudanças de uma linha levam cerca de 31 ms por mudança (Windows). O resultado é sempre exato, e nada confirmado se perdeu em cinco quedas forçadas. Do manual: um programa tem uma thread; outros processadores só por processos.
- **Por que importa aqui.** Obriga gravação em lote, tabelas separadas por execução e uma só máquina de API. Serve para os primeiros inquilinos; não serve para milhares.
- **O que pedimos.** (1) Um banco em Lume com índice em disco, leitura sem carregar tudo, e acesso por mais de uma máquina; o `timedb` do LumeOS e o `std/persist` são as duas metades de um. (2) Em `std/persist`, mudanças avulsas mais baratas sob disputa (agrupar o `fsync` de quem espera a trava) e leitura de uma chave sem abrir a tabela inteira. (3) Fila, sessões compartilhadas e trava entre máquinas sem PostgreSQL: hoje `std/jobs` e `std/pgshare` só existem sobre ele.
- **Pronto quando:** uma tabela de 10 milhões de linhas abre em menos de 1 s e responde uma chave em menos de 1 ms, e dois servidores em máquinas diferentes usam os mesmos dados.

### P7. Windows fica atrás no confinamento: o compilador não roda dentro da caixa

- **O que vimos (rodamos, `study/e1.src`).** O confinamento em si funciona nos dois sistemas: rede, escrita fora da caixa e programa sem fim são barrados. Mas `lume check` e `lume run` dentro de `confine_run_in` respondem `native bundling cannot copy source`, porque o compilador grava o cache dentro da própria instalação. No Linux contornamos sem sair da Lume: uma cópia da instalação por tarefa (241 MB), com `read` nela e `write` na pasta `build`. No Windows `std/confine` recusa `read` e `write`, e não há caminho.
- **Por que importa aqui.** Compilar o programa de um estranho é o trabalho central do executor. Sem isso no Windows, o LumeForge não mede a Lume no Windows com código de terceiros.
- **O que pedimos.** (1) Uma variável (`LUME_CACHE_DIR` ou o que for) que mande o cache e os arquivos de trabalho do compilador para outra pasta, por exemplo a da caixa: resolve nos dois sistemas e dispensa a cópia de 241 MB. (2) `read` e `write` em `std/confine` no Windows. (3) Um modo do compilador que não grave nada fora da pasta de saída.
- **Pronto quando:** `confine_run_in(box, lume, ["check", arquivo], "", confine_limits(..))` responde `OK` no Windows e no Linux, com a instalação só para leitura e compartilhada entre tarefas.
## Modelo de item

```
## N. Título em uma linha [pedido novo | resolvido na 2026.XX]

- **Programa:** `casos/N/main.src` (também registrado como caso no LumeForge)
- **Comando:** `lume check main.src`
- **Esperado:** ...
- **Aconteceu:** ... (mensagem inteira)
- **Por que importa:** ...
- **Pronto quando:** ...
```
