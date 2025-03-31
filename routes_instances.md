# instances (src/routes)

Path: `src/routes/instances.rs`

## Table of Contents

* [struct AppInstance](#struct-AppInstance)
* [struct PortMapping](#struct-PortMapping)
* [struct VolumeMapping](#struct-VolumeMapping)
* [struct AppInstanceRequest](#struct-AppInstanceRequest)
* [struct AppManager](#struct-AppManager)
* [fn new](#fn-new)
* [async fn list_instances](#async-fn-list_instances)
* [async fn get_instance](#async-fn-get_instance)
* [async fn create_instance](#async-fn-create_instance)
* [async fn start_instance](#async-fn-start_instance)
* [async fn stop_instance](#async-fn-stop_instance)
* [async fn restart_instance](#async-fn-restart_instance)
* [async fn update_instance](#async-fn-update_instance)
* [async fn delete_instance](#async-fn-delete_instance)
* [async fn list_images](#async-fn-list_images)
* [async fn stream_events](#async-fn-stream_events)
* [fn health_check](#fn-health_check)

## Public Items

### struct AppInstance

#### Definition

```rust
pub struct AppInstance {
    id: String,
    name: String,
    image: String,
    status: String,
    created_at: String,
    ports: Vec<PortMapping>,
    environment: HashMap<String, String>,
    volumes: Vec<VolumeMapping>,
    agent_id: String,
}
```

### struct PortMapping

#### Definition

```rust
pub struct PortMapping {
    host_port: u16,
    container_port: u16,
    protocol: String,
}
```

### struct VolumeMapping

#### Definition

```rust
pub struct VolumeMapping {
    host_path: String,
    container_path: String,
}
```

### struct AppInstanceRequest

#### Definition

```rust
pub struct AppInstanceRequest {
    name: String,
    image: String,
    ports: Option<Vec<PortMapping>>,
    environment: Option<HashMap<String, String>>,
    volumes: Option<Vec<VolumeMapping>>,
}
```

### struct AppManager

#### Definition

```rust
pub struct AppManager {
    docker: Docker,
    instances: Arc<Mutex<HashMap<String, AppInstance>>>,
}
```

### fn new

#### Definition

```rust
    pub fn new() -> Result<Self, String> {
        // Connect to Docker with default configuration
        // Works across platforms without additional config
        let docker = match Docker::connect_with_local_defaults() {
    // ... function body
}
```

### async fn list_instances

#### Definition

```rust
pub async fn list_instances(app_manager: &State<AppManager>) -> Json<Vec<AppInstance>> {
    let mut instances = Vec::new();
```

### async fn get_instance

#### Definition

```rust
pub async fn get_instance(id: String, app_manager: &State<AppManager>) -> Option<Json<AppInstance>> {
    // Get container details via Docker API
    match app_manager.docker.inspect_container(&id, None).await {
    // ... function body
}
```

### async fn create_instance

#### Definition

```rust
pub async fn create_instance(app_req: Json<AppInstanceRequest>, app_manager: &State<AppManager>) -> Result<Json<AppInstance>, String> {
    // Prepare container configuration
    let name = app_req.name.clone();
```

### async fn start_instance

#### Definition

```rust
pub async fn start_instance(id: String, app_manager: &State<AppManager>) -> Result<Json<AppInstance>, String> {
    // Start container
    match app_manager.docker.start_container(&id, None::<StartContainerOptions<String>>).await {
    // ... function body
}
```

### async fn stop_instance

#### Definition

```rust
pub async fn stop_instance(id: String, app_manager: &State<AppManager>) -> Result<Json<AppInstance>, String> {
    // Stop container
    let options = Some(StopContainerOptions {
    // ... function body
}
```

### async fn restart_instance

#### Definition

```rust
pub async fn restart_instance(id: String, app_manager: &State<AppManager>) -> Result<Json<AppInstance>, String> {
    // Restart container
    let options = Some(bollard::container::RestartContainerOptions {
    // ... function body
}
```

### async fn update_instance

#### Definition

```rust
pub async fn update_instance(id: String, update_req: Json<AppInstanceRequest>, app_manager: &State<AppManager>) -> Result<Json<AppInstance>, String> {
    // For updating, we generally need to:
    // 1. Stop the existing container
    // 2. Remove it (but keep volumes if they're managed externally)
    // 3. Create a new one with the updated config
    // 4. Start it
    
    // This is a simplified implementation
    // In practice, you'd want to check what actually changed and handle it accordingly
    
    // First, stop the container
    let stop_result = stop_instance(id.clone(), app_manager).await;
```

### async fn delete_instance

#### Definition

```rust
pub async fn delete_instance(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    // Remove container
    let options = Some(RemoveContainerOptions {
    // ... function body
}
```

### async fn list_images

#### Definition

```rust
pub async fn list_images(app_manager: &State<AppManager>) -> Json<Vec<String>> {
    let mut images = Vec::new();
```

### async fn stream_events

#### Definition

```rust
pub async fn stream_events(app_manager: &State<AppManager>) -> String {
    // This would typically be implemented with Server-Sent Events or WebSockets
    // For this example, we'll just demonstrate the Docker events API
    
    let options = Some(EventsOptions::<String> {
    // ... function body
}
```

### fn health_check

#### Definition

```rust
pub fn health_check() -> String {
    "App Manager is healthy".to_string()
    // ... function body
}
```

