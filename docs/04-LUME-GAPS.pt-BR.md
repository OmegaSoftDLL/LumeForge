# 04 — Restrições da Lume encontradas pelo LumeForge

Para os desenvolvedores da Lume. Cada item traz um programa pequeno que mostra o defeito, o que esperávamos, o que aconteceu, e "pronto quando". Uma restrição nunca é contornada com outra linguagem: fica escrita aqui e o trabalho segue em outro módulo.

Entrega instalada: `lume 1.3.0`, `2026.52 (2187f5d9)`.

## Itens abertos

Nenhum ainda. O LumeForge não foi começado; só os programas de estudo foram escritos.

## Observações da fase de estudo (27/12/2026)

Rodamos programas pequenos (pasta `study/`) antes de escrever o LumeForge. Estas observações ainda não são pedidos: cada uma vira item, com seu programa, quando o módulo que depende dela começar.

1. **`lume` não roda dentro de `std/confine`.** `confine_run_in(box, lume, ["check", arquivo], "", limites)` responde `native bundling cannot copy source`, no Windows e no Linux, porque o compilador grava o cache dentro da própria instalação (`build/cache`, `build/driver-cache`). No Linux funciona dando ao programa uma cópia só dele da instalação (241 MB), com `read` na cópia e `write` na pasta `build` dela. No Windows `std/confine` recusa `read` e `write`, então não há caminho. O que ajudaria: uma variável que aponte o cache para outra pasta (por exemplo a pasta da caixa), ou `read`/`write` no Windows. Programa: `study/e1.src`.
2. **`lume channel add 1.2.0 --from=PASTA` recusa a versão pública 1.2.0**, porque o `what-may-break.md` dela não tem a seção `## 1.2.0`. As versões anteriores à regra não entram como canal; rodam só da própria pasta.
3. **O mesmo erro tem dois códigos:** `fn half(x: int) -> int = x / 2` com `half("ten")` é `T2001` no `lume check` e `[T0001]` no `lume build`. Programa: `study/wrong2.src`.
4. **Sem tipo escrito, o erro passa:** `fn half(x) = x / 2` com `half("ten")` dá `OK` no `lume check` e para em execução com "arithmetic needs integers". É a pendência D1 do LumeScada num programa de duas linhas. Programa: `study/wrong3.src`.
5. **`lume check --json` mostra só a primeira fase que falha:** com um erro de nome e um erro de tipo no mesmo arquivo, só o de nome aparece em `diagnostics`.
6. **O alvo `lumb` recusa `match`** (`[T0900]`), então a comparação entre alvos com ele vale só para programas simples. Programa: `study/tg.src`.
7. **`std/persist` não tem texto no `lume explain` nem no `lume manual ai persist`** além dos nomes das funções; o uso está só no cabeçalho de `compiler/stage1/persist.src`. `lume manual ai for database` não o lista.
8. **`std/persist` é lento em mudanças avulsas com vários programas:** 4 programas fazendo 300 mudanças de uma linha cada levaram 37 s (cerca de 31 ms por mudança, Windows). O resultado é exato (1200). Programa: `study/p2.src`.
9. `lume help --json` e `lume <comando> --help` responderam no Windows nesta entrega; a nota que dizia depender do driver de Linux não se confirmou aqui.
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
