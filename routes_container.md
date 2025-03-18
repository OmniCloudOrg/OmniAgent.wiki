# container (src/routes)

Path: `src/routes/container.rs`

## Table of Contents

* [fn get_containers](#fn-get_containers)
* [fn create_container](#fn-create_container)
* [fn delete_container](#fn-delete_container)
* [fn update_container](#fn-update_container)

## Public Items

### fn get_containers

#### Definition

```rust
pub fn get_containers() -> String {
    "Hello, world!".to_string()
}

#[post("/containers")]
pub fn create_container() -> String {
    // ... function body
}
```

### fn create_container

#### Definition

```rust
pub fn create_container() -> String {
    "Hello, world!".to_string()
}

#[delete("/containers")]
pub fn delete_container() -> String {
    // ... function body
}
```

### fn delete_container

#### Definition

```rust
pub fn delete_container() -> String {
    "Hello, world!".to_string()
}

#[patch("/containers")]
pub fn update_container() -> String {
    // ... function body
}
```

### fn update_container

#### Definition

```rust
pub fn update_container() -> String {
    "Hello, world!".to_string()
    // ... function body
}
```

