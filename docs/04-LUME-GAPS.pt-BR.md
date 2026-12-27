# 04 — Restrições da Lume encontradas pelo LumeForge

Para os desenvolvedores da Lume. Cada item traz um programa pequeno que mostra o defeito, o que esperávamos, o que aconteceu, e "pronto quando". Uma restrição nunca é contornada com outra linguagem: fica escrita aqui e o trabalho segue em outro módulo.

Entrega instalada: `lume 1.3.0`, `2026.52 (2187f5d9)`.

## Itens abertos

Nenhum ainda. O projeto está na fase de plano e nenhum programa foi escrito.

## Observações da fase de plano (não são pedidos)

1. `lume channel list` responde "no versions in /c/Lume/versions". Comparar duas entregas, que é o centro do LumeForge, depende de as entregas anteriores poderem ser instaladas lado a lado com `lume channel add`. Ainda não tentamos.
2. `lume help --json` e `lume <comando> --help` dizem que só existem no driver nativo de Linux x86-64; no Windows quem responde é `scripts/lume_legacy.sh`. O `runner` do Windows vai depender disso. Ainda não medimos o que falta.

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
