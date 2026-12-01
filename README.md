# bidama-yomi

yomi (読み): reading — blue's reader written in blue (F1 of docs/pure-blue/front-tower-conformance.md): the lexer, the tokens and byte spans blue-lang-syntax's lexer gives, and the parser, the tree `parse_program_tree` gives with spans; it owns the operator table both lexers read

yomi (読み): a blue bidama: reading — blue's reader written in blue (F1 of docs/pure-blue/front-tower-conformance.md)

## Use

In a project's Bluefile:

```
source("bidama-yomi", "github:pleme-io/bidama-yomi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("yomi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/yomi/yomi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/yomi` with its history.
