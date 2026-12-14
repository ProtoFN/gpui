gpui: Make `Svg::data` accept `Cow<'static, [u8]>`. [Fix function calls](#migration) in rare cases.

## Fix function calls

Actually it now accepts `impl Into<Cow<'static, [u8]>>`.
It may be a breaking change in rare cases where generics are defined by use.

```rust
let element = svg().data(bytes.into());
```

You need to remove that unambiguous `into`.

```rust
let element = svg().data(bytes);
```
