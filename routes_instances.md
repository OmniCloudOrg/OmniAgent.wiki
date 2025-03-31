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
* [async fn get_instance_logs](#async-fn-get_instance_logs)
* [async fn get_instance_stats](#async-fn-get_instance_stats)
* [async fn pause_instance](#async-fn-pause_instance)
* [async fn unpause_instance](#async-fn-unpause_instance)
* [async fn inspect_instance](#async-fn-inspect_instance)
* [struct VolumeInfo](#struct-VolumeInfo)
* [async fn list_volumes](#async-fn-list_volumes)
* [struct VolumeCreateRequest](#struct-VolumeCreateRequest)
* [async fn create_volume](#async-fn-create_volume)
* [async fn delete_volume](#async-fn-delete_volume)
* [struct NetworkInfo](#struct-NetworkInfo)
* [struct NetworkContainerInfo](#struct-NetworkContainerInfo)
* [async fn list_networks](#async-fn-list_networks)
* [struct NetworkCreateRequest](#struct-NetworkCreateRequest)
* [async fn create_network](#async-fn-create_network)
* [async fn delete_network](#async-fn-delete_network)
* [async fn connect_instance_to_network](#async-fn-connect_instance_to_network)
* [async fn disconnect_instance_from_network](#async-fn-disconnect_instance_from_network)
* [struct AgentInfo](#struct-AgentInfo)
* [struct SystemResources](#struct-SystemResources)
* [async fn get_agent_info](#async-fn-get_agent_info)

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
}

#[get("/instances/<id>/logs")]
pub async fn get_instance_logs(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    // ... function body
}
```

### async fn get_instance_logs

#### Definition

```rust
pub async fn get_instance_logs(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    let options = Some(bollard::container::LogsOptions::<String> {
    // ... function body
}
```

### async fn get_instance_stats

#### Definition

```rust
pub async fn get_instance_stats(id: String, app_manager: &State<AppManager>) -> Result<Json<bollard::container::Stats>, String> {
    match app_manager.docker.stats(&id, Some(bollard::container::StatsOptions { 
        stream: false,
        one_shot: true,
    })).try_next().await {
    // ... function body
}
```

### async fn pause_instance

#### Definition

```rust
pub async fn pause_instance(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    match app_manager.docker.pause_container(&id).await {
    // ... function body
}
```

### async fn unpause_instance

#### Definition

```rust
pub async fn unpause_instance(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    match app_manager.docker.unpause_container(&id).await {
    // ... function body
}
```

### async fn inspect_instance

#### Definition

```rust
pub async fn inspect_instance(id: String, app_manager: &State<AppManager>) -> Result<Json<bollard::models::ContainerInspectResponse>, String> {
    match app_manager.docker.inspect_container(&id, None).await {
    // ... function body
}
```

### struct VolumeInfo

#### Definition

```rust
pub struct VolumeInfo {
    name: String,
    mountpoint: String,
    labels: HashMap<String, String>,
    created_at: String,
}
```

### async fn list_volumes

#### Definition

```rust
pub async fn list_volumes(app_manager: &State<AppManager>) -> Result<Json<Vec<VolumeInfo>>, String> {
    match app_manager.docker.list_volumes::<String>(None).await {
    // ... function body
}
```

### struct VolumeCreateRequest

#### Definition

```rust
pub struct VolumeCreateRequest {
    name: String,
    labels: Option<HashMap<String, String>>,
}
```

### async fn create_volume

#### Definition

```rust
pub async fn create_volume(volume_req: Json<VolumeCreateRequest>, app_manager: &State<AppManager>) -> Result<Json<VolumeInfo>, String> {
    let options = bollard::volume::CreateVolumeOptions {
    // ... function body
}
```

### async fn delete_volume

#### Definition

```rust
pub async fn delete_volume(name: String, app_manager: &State<AppManager>) -> Result<String, String> {
    match app_manager.docker.remove_volume(&name, None).await {
    // ... function body
}
```

### struct NetworkInfo

#### Definition

```rust
pub struct NetworkInfo {
    id: String,
    name: String,
    driver: String,
    scope: String,
    containers: HashMap<String, NetworkContainerInfo>,
}
```

### struct NetworkContainerInfo

#### Definition

```rust
pub struct NetworkContainerInfo {
    name: String,
    endpoint_id: String,
    ipv4_address: String,
}
```

### async fn list_networks

#### Definition

```rust
pub async fn list_networks(app_manager: &State<AppManager>) -> Result<Json<Vec<NetworkInfo>>, String> {
    match app_manager.docker.list_networks::<String>(None).await {
    // ... function body
}
```

### struct NetworkCreateRequest

#### Definition

```rust
pub struct NetworkCreateRequest {
    name: String,
    driver: Option<String>,
    labels: Option<HashMap<String, String>>,
}
```

### async fn create_network

#### Definition

```rust
pub async fn create_network(network_req: Json<NetworkCreateRequest>, app_manager: &State<AppManager>) -> Result<Json<NetworkInfo>, String> {
    let options = bollard::network::CreateNetworkOptions {
    // ... function body
}
```

### async fn delete_network

#### Definition

```rust
pub async fn delete_network(id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    match app_manager.docker.remove_network(&id).await {
    // ... function body
}
```

### async fn connect_instance_to_network

#### Definition

```rust
pub async fn connect_instance_to_network(id: String, network_id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    let options = bollard::network::ConnectNetworkOptions {
    // ... function body
}
```

### async fn disconnect_instance_from_network

#### Definition

```rust
pub async fn disconnect_instance_from_network(id: String, network_id: String, app_manager: &State<AppManager>) -> Result<String, String> {
    let options = bollard::network::DisconnectNetworkOptions {
    // ... function body
}
```

### struct AgentInfo

#### Definition

```rust
pub struct AgentInfo {
    id: String,
    name: String,
    version: String,
    platform: String,
    instance_count: usize,
    status: String,
    resources: SystemResources,
}
```

### struct SystemResources

#### Definition

```rust
pub struct SystemResources {
    cpu_count: usize,
    memory_total: u64,
    memory_available: u64,
    disk_total: u64,
    disk_available: u64,
}
```

### async fn get_agent_info

#### Definition

```rust
pub async fn get_agent_info(app_manager: &State<AppManager>) -> Json<AgentInfo> {
    // Get Docker engine info
    let info = match app_manager.docker.info().await {
    // ... function body
}
```

