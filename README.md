# hello-clank

A minimal public Clank library. Exposes `hello` and `farewell` from two
separate source files — one flat package namespace.

## Install

```bash
clank pkg add github.com/dalurness/hello-clank          # newest release
clank pkg add github.com/dalurness/hello-clank@1.1.0    # 1.1.0 or later 1.x
```

## Usage

```clank
use &hello-clank

main : () -> <io> () =
  print(hello-clank.hello())
```

Or import selectively / with an alias:

```clank
use &hello-clank (hello, farewell)
use &hello-clank as hc
```

## API

### `hello : () -> <> Str`

Returns `"Hello, world!"`. Pure, no effects.

### `farewell : (name: Str) -> <> Str`

Returns `"Goodbye, <name>!"`. Pure, no effects.

## Development

```bash
clank test src                    # run tests
clank fmt src/hello-clank.clk     # format
```
