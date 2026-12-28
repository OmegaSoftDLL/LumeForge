# 04 — Restrições da Lume encontradas pelo LumeForge

Para os desenvolvedores da Lume. Cada item traz um programa pequeno que mostra o defeito, o que esperávamos, o que aconteceu, e "pronto quando". Duas regras de ouro do dono (27/12/2026):

1. **Nada entra neste documento sem issue no GitHub.** Cada pendência, dívida ou pedido tem a sua, com o rótulo `lume-toolchain`, e o número fica ao lado do item.
2. **Um problema da linguagem nunca é contornado**, nem com outra linguagem nem com um desvio em Lume. O que depende dele para, com o número da issue, e o trabalho segue em outra parte até a solução vir dos desenvolvedores da Lume.

Entrega instalada: `lume 1.3.0`, `2026.52.1 (df4d069f)`; o estudo rodou na `2026.52 (2187f5d9)`.

## Itens abertos

### 1. Um contrato provado no próprio arquivo vira `runtime_checked` em quem o usa junto com `std/table` — [#12](https://github.com/OmegaSoftDLL/LumeForge/issues/12)

- **Programa:** `study/v1_rank.src` e `study/v1_user.src`
- **Comando:** `lume certify study/v1_rank.src` e `lume certify study/v1_user.src`
- **Esperado:** o contrato de `rank` com o mesmo estado nos dois.
- **Aconteceu:** `proven` no arquivo dele; `runtime_checked` no arquivo que o usa, e `lume verify` diz `not proven in imported modules: rank`. Sem `use std/table`, ou com três comparações em vez de quatro, é `proven`.
- **Por que importa:** as regras do LumeForge ficam no módulo `core`, provadas lá; todo módulo que usa `core` e `std/persist` mostra `core_role_rank` como não provado. O certificado do motor de vereditos (fase 6) não pode dizer isso de algo provado.
- **O que não fazemos:** não reescrevemos a regra para caber (seria contorno). `core` segue provado no próprio arquivo; a fase 6 espera esta issue.
- **Pronto quando:** `lume certify study/v1_user.src` responde `proven` para `rank`.

### 2. `lume prove` decide a lei que diz "é verdadeiro" e não a gêmea que diz "é falso" — [#15](https://github.com/OmegaSoftDLL/LumeForge/issues/15) — **provador resolvido na 2026.52.4; a lei espera a #26**

- **Programa:** `study/l1.src`
- **Comando:** `lume prove study/l1.src`
- **Esperado:** as duas leis `proven` (são as duas metades de uma frase).
- **Aconteceu:** `past_its_time_is_free` é `proven`; `before_its_time_is_kept` (`not free(..)`, ou `free(..) == false`) é `runtime_checked`, sem contraexemplo. E `lume verify` falha no arquivo que tem a lei.
- **Por que importa:** é a regra da fila: um trabalho antes do prazo é de quem o pegou. A metade que protege o executor é a que não se prova.
- **O que não fazemos:** a lei não foi reescrita numa forma que o provador aceite. Ela saiu de `core/rules.src` com um comentário e o número da issue, a regra fica garantida por teste (`test_jobs`), e a lei volta como está escrita quando a issue fechar.
- **Pronto quando:** `lume prove study/l1.src` responde `proven` nas duas.

### 3. `lume prove` não decide uma lei sobre uma função que ramifica num argumento `bool` — [#16](https://github.com/OmegaSoftDLL/LumeForge/issues/16) — **provador resolvido na 2026.52.4; a lei espera a #26**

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
- **Pronto quando:** `lume build --cert study/c1.src -o c1` termina com status 0.

### 5. MCP: não há módulo da biblioteca para servir ferramentas, e o manual não leva a `io_read_byte` nem a `json_lines_in` — [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18)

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
- **O que não fazemos:** nenhum casador próprio, nenhuma "limpeza" de padrão à mão, nenhum processo por busca. As assinaturas do LumeForge são código e trecho de texto por enquanto; a expressão regular espera esta issue.
- **Pronto quando:** `lume run study/r1.src slow 24` responde em milissegundos ou diz que o limite foi atingido, e um padrão pode ser testado por uma função da `std/regex`.

### 7. A forma segura de capturar uma falha (`__lume_p_tbody`) não se acha: nenhuma linha no manual, nome com dois sublinhados — [#20](https://github.com/OmegaSoftDLL/LumeForge/issues/20)

- **Programa:** qualquer um que chame `match __lume_p_tbody(fn(u) => trabalho(u))` (rodamos com `std/regex` e um padrão malformado: o programa segue).
- **Comando:** `lume manual ai for try`, `for catch`, `for fail`, `for failure`, `for error`, `for recover`; `lume explain try`.
- **Esperado:** uma linha que leve à captura de falha.
- **Aconteceu:** todas respondem `no line has '...'`. `lume explain ctfail` fala em "try"; `__lume_p_tbody` aparece uma vez, numa frase sobre nomes que começam com `__`.
- **Por que importa:** um serviço não pode encerrar porque um pedido trouxe um texto que a biblioteca recusa. Concluímos, errado, que a Lume não capturava falha.
- **O que não fazemos:** não usamos `__lume_p_tbody` no LumeForge: um nome desse formato pode mudar sem aviso.
- **Pronto quando:** `lume manual ai for failure` responde com uma linha, e o nome que ela dá é um que um programa pode usar.

### 8. `lume prove` não diz por que não decidiu uma lei — [#21](https://github.com/OmegaSoftDLL/LumeForge/issues/21)

- **Programa:** `study/l2.src` (e `study/l1.src`)
- **Comando:** `lume prove study/l2.src`
- **Esperado:** o motivo de a lei ficar sem prova.
- **Aconteceu:** `"status":"runtime_checked"` com `"counterexample":""` e nada mais. Para achar que a causa da #16 é o argumento `bool` escrevemos cinco variações do programa à mão.
- **Por que importa:** lei não decidida reprova no `lume verify`. Quem a escreveu precisa saber se muda a lei, muda a função ou relata um limite do provador; hoje os três casos têm a mesma cara.
- **O que não fazemos:** não reescrevemos a lei até alguma forma passar.
- **Pronto quando:** `lume prove study/l2.src` diz onde a prova parou, sem um segundo programa.

### 9. Chaves num texto: o que `}}` escreve depende do resto do literal, e mover um `+` muda a saída — [#22](https://github.com/OmegaSoftDLL/LumeForge/issues/22)

- **Programa:** `study/b1.src`
- **Comando:** `lume run study/b1.src`
- **Esperado:** as linhas 2 e 4, que são o mesmo texto cortado em lugares diferentes por um `+`, escrevem o mesmo.
- **Aconteceu:** a linha 2 escreve `{"a":{"b":1}}`; a linha 4 escreve `{"a":{"b":1}` (falta uma chave), com o aviso W0006.
- **Por que importa:** JSON escrito à mão é cortado por `+` onde entra um valor. No LumeForge uma resposta de erro da CLI e um pedido de teste saíram com uma chave a menos; o programa compilou e rodou.
- **O que não fazemos:** não evitamos chaves em texto; onde importa, o JSON é feito com `std/json`.
- **Pronto quando:** as linhas 2 e 4 de `study/b1.src` escrevem o mesmo texto, ou a linha 4 não compila.

### 10. `std/httpd`: as rotas de um serviço não dão a sua descrição OpenAPI — [#23](https://github.com/OmegaSoftDLL/LumeForge/issues/23)

- **Programa:** `openapi/openapi.src` (a descrição escrita à mão) e `client/lfapi.src` (o cliente que `lume new client` escreve dela).
- **Comando:** `lume explain httpd_openapi`, `openapi_write`, `httpd_describe`.
- **Esperado:** uma função que dê a descrição a partir das rotas declaradas.
- **Aconteceu:** nenhuma existe. O caminho inverso existe e funciona: `lume new client` escreveu 17 funções e 14 tipos, e o cliente falou com o serviço na primeira execução.
- **Por que importa:** cada rota é dita duas vezes (`httpd_route` e a descrição), e as duas podem divergir.
- **O que não fazemos:** nada foi contornado; a descrição é feita com `std/json` e um teste escreve o cliente de novo e chama o serviço com ele. É pedido, e o produto não espera por ele.
- **Pronto quando:** um serviço de três rotas dá a sua descrição sem uma segunda lista delas.
### 11. `std/http`: nenhuma política impede o cliente de ir para dentro da rede quando o endereço foi escrito por outra pessoa (SSRF) — [#24](https://github.com/OmegaSoftDLL/LumeForge/issues/24)

- **Programa:** `study/h1.src`
- **Comando:** `lume run study/h1.src`
- **Esperado:** na política mais estrita, um endereço que leva a esta máquina ou à rede interna é recusado sem tentativa de conexão.
- **Aconteceu:** `https://127.0.0.1:9/` e `https://localhost:9/` respondem `cannot connect`: o cliente tentou. As três políticas olham só o esquema (`http`/`https`). `https://[::1]:9/` é `bad URL` (literal IPv6 não é lido).
- **Por que importa:** webhook, avatar ou link digitado por um cliente é endereço escrito por outra pessoa; com isso o serviço serve para olhar a própria rede (inclusive `169.254.169.254`). Checagem no texto do endereço não vale: o nome é resolvido de novo na conexão, e um redirecionamento leva a outro lugar.
- **O que não fazemos:** nenhuma checagem própria do host, nenhum resolvedor ao lado do cliente. **Os webhooks que o LumeForge envia (fase 11) esperam esta issue.**
- **Pronto quando:** `lume run study/h1.src`, com o transporte novo, diz nas linhas 2 e 3 que o endereço não é público, sem tentar conectar.
### 12. `use a/b` é achado na pasta acima do projeto, fora dele, e a referência não diz onde um módulo é procurado — [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25)

- **Programa:** `study/up/` (`lib/m.src` e o projeto `proj/` com `lume.toml` próprio)
- **Comando:** `cd study/up/proj && lume run a.src`
- **Esperado:** módulo não encontrado: não há `lib/` no projeto nem em `lume_modules`.
- **Aconteceu:** imprime `1`: o módulo veio da pasta de cima. Três pastas abaixo não acha.
- **Por que importa:** escrevemos `use forgedb/forgedb` onde era `use forgedb`; compilou e os testes passaram com um fonte que não era o pacote instalado nem o hash do `lume.lock`, sem aviso. O mesmo projeto, copiado uma pasta abaixo, não compila.
- **O que não fazemos:** nada depende disso; o exemplo usa `use forgedb`.
- **Pronto quando:** o comando acima diz que o módulo não foi encontrado (ou avisa com o caminho), e a referência traz a ordem de busca.
### 13. `lume certify` não confere o termo de prova de uma lei que o `lume prove` agora prova, e o `lume verify` reprova o arquivo — [#26](https://github.com/OmegaSoftDLL/LumeForge/issues/26)

- **Programa:** `study/l1.src` e `study/l2.src`
- **Comando:** `lume prove study/l2.src` e `lume certify study/l2.src` (entrega 2026.52.4)
- **Esperado:** o que o provador prova, o certificado confere.
- **Aconteceu:** `prove`: 2 de 2. `certify`: `"badge":"unverified"`, status 3, com `"checked":false` no termo `(if false (== 3 1) (== 1 1))` (e, no `l1`, `(== (< until now) 0)`). A resposta não diz qual termo foi recusado nem por quê; achamos contando `"checked":false`.
- **Por que importa:** `lume verify` é o portão de todo arquivo do LumeForge. As três leis voltaram ao `core/rules.src` (24 de 24 provadas) e o arquivo reprovou; saíram de novo.
- **O que não fazemos:** não reescrevemos as leis com `0` e `1` no lugar do `bool`.
- **Pronto quando:** `lume certify study/l1.src` e `study/l2.src` terminam com status 0, e `lume verify core/rules.src` passa com as três leis.
### Onde a Lume custou no LumeForge, e a issue de cada ponto (27/12/2026)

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
| [#13](https://github.com/OmegaSoftDLL/LumeForge/issues/13) | Igual | `lume certify --outside core/rules.src` sem Lean: `"ran":false` e status 0. |
| [#17](https://github.com/OmegaSoftDLL/LumeForge/issues/17) | Igual | `lume build --cert study/c1.src`: as duas leis da `std/deflate` não provadas, status 3. |
| [#2](https://github.com/OmegaSoftDLL/LumeForge/issues/2), [#3](https://github.com/OmegaSoftDLL/LumeForge/issues/3) | Iguais | `study/wrong3.src` passa no `lume check`; `T2001` no check, `T0001` no run. |
| [#18](https://github.com/OmegaSoftDLL/LumeForge/issues/18) a [#25](https://github.com/OmegaSoftDLL/LumeForge/issues/25) | Iguais | `study/r1.src` (22 letras: 21,7 s), `b1.src`, `h1.src`, `up/`; `lume manual ai for stdin | mcp | failure | try` sem linha; `lume explain re_check | httpd_openapi` sem resposta. Abertas hoje, depois do corte desta entrega. |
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
| P3 dialeto | [#5](https://github.com/OmegaSoftDLL/LumeForge/issues/5) |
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
