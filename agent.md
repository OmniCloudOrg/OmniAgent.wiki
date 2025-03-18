# agent (src)

Path: `src/agent.rs`

## Table of Contents

* [struct Agent](#struct-Agent)
* [fn new](#fn-new)
* [fn id](#fn-id)
* [fn name](#fn-name)
* [fn version](#fn-version)
* [async fn start](#async-fn-start)

## Public Items

### struct Agent

#### Definition

```rust
pub struct Agent {
    id: Uuid,
    name: String,
    version: String,
}
```

### fn new

#### Definition

```rust
    pub fn new(name: String, version: String) -> Self {
        Self {
    // ... function body
}
```

### fn id

#### Definition

```rust
    pub fn id(&self) -> Uuid {
        self.id
    }
    
    pub fn name(&self) -> &str {
    // ... function body
}
```

### fn name

#### Definition

```rust
    pub fn name(&self) -> &str {
        &self.name
    }
    
    pub fn version(&self) -> &str {
    // ... function body
}
```

### fn version

#### Definition

```rust
    pub fn version(&self) -> &str {
        &self.version
    }
    pub async fn start() -> Result<Self, std::io::Error> {
    // ... function body
}
```

### async fn start

#### Definition

```rust
    pub async fn start() -> Result<Self, std::io::Error> {
        let agent = Agent::new("OmniAgent".to_string(), env!("CARGO_PKG_VERSION").to_string());
```

