# Wick

An experimental configuration language with inline schemas, written in
TypeScript using ANTLR.

> [!NOTE]
> I discontinued Wick in 2023. I ended up using JSON, as most of the times, because it was
> simpler for what I needed.

## Background

I wanted to learn ANTLR and see what went into building a language of
my own. Wick was my way of trying that out on a small scale. The idea
was to put the rules for a configuration file right next to the values.

## Example

```text
@schema {
    server {
        listen: str int
        debug: bool
    }
}

server {
    listen "localhost" 8080
    debug false
}
```

## Looking back

One thing Wick taught me was where parsing ends and validation begins.
Change `8080` to `"8080"` and the file still parses. It's the
[schema checker](./packages/wick-core/src/ast/WickWalker.ts) that catches
the string where `listen` expects an integer.

If you're curious about the implementation, start with the
[grammar](./packages/wick-core/grammar) and follow it into the
[parser](./packages/wick-core/src/ast/ModuleParser.ts). I also added
[VS Code syntax highlighting](./packages/wick-extension-vscode), but
never connected `wick check` to the parser.

## License

[MIT](./LICENSE)
