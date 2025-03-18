# index (src/routes)

Path: `src/routes/index.rs`

## Table of Contents

* [fn index](#fn-index)

## Public Items

### fn index

#### Definition

```rust
pub fn index(routes: &State<Vec<Route>>) -> content::RawHtml<String> {
    let routes_html = generate_routes_html(routes);
```

