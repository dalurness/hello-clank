# hello-clank

A minimal public Clank library that exposes a single `hello` function.

## Install

Add to your `clank.pkg`:

```
[deps]
hello-clank = { github = "<owner>/hello-clank", version = ">=0.1.0" }
```

Then run `clank pkg resolve`.

## Usage

```
use hello-clank (hello)

main : () -> <io> () =
  print(hello())
```

Output:

```
Hello, world!
```

## API

### `hello : () -> <> Str`

Returns the string `"Hello, world!"`. Pure, no effects.

## Development

```bash
clank check src/hello-clank.clk   # type-check
clank test src                    # run tests
clank fmt src/hello-clank.clk     # format
```
"# hello-clank" 
