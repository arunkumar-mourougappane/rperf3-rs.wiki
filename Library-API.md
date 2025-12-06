# Library API

Using rperf3-rs as a Rust library in your projects.

## Overview

rperf3-rs can be embedded as a library in your Rust applications, allowing you to:

- Integrate network performance testing into monitoring systems
- Build custom testing tools with specialized logic
- Automate performance validation in CI/CD pipelines
- Create network diagnostic tools

## Adding as a Dependency

Add to your `Cargo.toml`:

```toml
[dependencies]
rperf3 = "0.5.0"  # Check crates.io for latest version
```

Or if building from source:

```toml
[dependencies]
rperf3 = { path = "../rperf3-rs" }
```

## Basic Usage

### Running a Client Test

```rust
use rperf3::{RperfClient, RperfConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create configuration
    let config = RperfConfig::default()
        .with_host("192.168.1.100".to_string())
        .with_port(5199)
        .with_duration(10)
        .with_interval(1.0);

    // Create and run client
    let client = RperfClient::new(config);
    let result = client.run().await?;

    println!("Average throughput: {} Gbits/sec", 
             result.bits_per_second() / 1_000_000_000.0);

    Ok(())
}
```

### Running a Server

```rust
use rperf3::{RperfServer, RperfConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create server configuration
    let config = RperfConfig::default()
        .with_port(5199);

    // Create and run server
    let server = RperfServer::new(config);
    
    // Server runs until interrupted
    server.run().await?;

    Ok(())
}
```

## Configuration API

### RperfConfig Methods

```rust
impl RperfConfig {
    // Create default configuration
    pub fn default() -> Self;

    // Connection settings
    pub fn with_host(self, host: String) -> Self;
    pub fn with_port(self, port: u16) -> Self;
    pub fn with_bind_address(self, addr: String) -> Self;

    // Protocol settings
    pub fn with_udp(self, udp: bool) -> Self;
    pub fn with_bandwidth(self, bps: u64) -> Self;

    // Test parameters
    pub fn with_duration(self, seconds: u64) -> Self;
    pub fn with_interval(self, seconds: f64) -> Self;
    pub fn with_reverse(self, reverse: bool) -> Self;
    pub fn with_parallel(self, streams: usize) -> Self;

    // Output settings
    pub fn with_json(self, json: bool) -> Self;
}
```

### Configuration Examples

**TCP Test with Custom Port:**

```rust
let config = RperfConfig::default()
    .with_host("server.example.com".to_string())
    .with_port(8080)
    .with_duration(30);
```

**UDP Test with Bandwidth Limit:**

```rust
let config = RperfConfig::default()
    .with_host("192.168.1.100".to_string())
    .with_udp(true)
    .with_bandwidth(100_000_000);  // 100 Mbps in bps
```

**Reverse Mode Test:**

```rust
let config = RperfConfig::default()
    .with_host("192.168.1.100".to_string())
    .with_reverse(true)
    .with_interval(0.5);
```

**Parallel Streams:**

```rust
let config = RperfConfig::default()
    .with_host("192.168.1.100".to_string())
    .with_parallel(4);
```

## Working with Results

### Result Structure

```rust
pub struct TestResult {
    pub duration: f64,
    pub bytes_sent: u64,
    pub bytes_received: u64,
    // ... additional fields
}

impl TestResult {
    pub fn bits_per_second(&self) -> f64;
    pub fn megabits_per_second(&self) -> f64;
    pub fn gigabits_per_second(&self) -> f64;
}
```

### Accessing Results

```rust
let result = client.run().await?;

println!("Duration: {} seconds", result.duration);
println!("Bytes sent: {}", result.bytes_sent);
println!("Throughput: {:.2} Gbits/sec", result.gigabits_per_second());
```

## Advanced Usage

### Using Callbacks

Track progress with callbacks:

```rust
use rperf3::{RperfClient, RperfConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = RperfConfig::default()
        .with_host("192.168.1.100".to_string())
        .with_interval(1.0);

    let client = RperfClient::new(config);

    // Set up callback for interval reports
    client.on_interval(|stats| {
        println!("Current throughput: {:.2} Mbits/sec", 
                 stats.bits_per_second / 1_000_000.0);
    });

    let result = client.run().await?;
    Ok(())
}
```

### Handling Errors

```rust
use rperf3::{RperfClient, RperfConfig, RperfError};

#[tokio::main]
async fn main() {
    let config = RperfConfig::default()
        .with_host("192.168.1.100".to_string());

    let client = RperfClient::new(config);

    match client.run().await {
        Ok(result) => {
            println!("Test completed: {:.2} Gbits/sec", 
                     result.gigabits_per_second());
        }
        Err(RperfError::ConnectionFailed(msg)) => {
            eprintln!("Failed to connect: {}", msg);
        }
        Err(RperfError::Timeout) => {
            eprintln!("Test timed out");
        }
        Err(e) => {
            eprintln!("Test failed: {}", e);
        }
    }
}
```

### Graceful Cancellation

```rust
use rperf3::{RperfClient, RperfConfig};
use tokio::time::{timeout, Duration};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = RperfConfig::default()
        .with_host("192.168.1.100".to_string())
        .with_duration(60);

    let client = RperfClient::new(config);

    // Run with timeout
    match timeout(Duration::from_secs(30), client.run()).await {
        Ok(Ok(result)) => {
            println!("Completed: {:.2} Gbits/sec", result.gigabits_per_second());
        }
        Ok(Err(e)) => {
            eprintln!("Test error: {}", e);
        }
        Err(_) => {
            eprintln!("Test exceeded timeout");
        }
    }

    Ok(())
}
```

## Integration Examples

### CI/CD Pipeline

```rust
use rperf3::{RperfClient, RperfConfig};

async fn validate_network_performance() -> Result<(), String> {
    let config = RperfConfig::default()
        .with_host("test-server.local".to_string())
        .with_duration(10);

    let client = RperfClient::new(config);
    let result = client.run().await
        .map_err(|e| format!("Test failed: {}", e))?;

    let throughput_gbps = result.gigabits_per_second();
    
    if throughput_gbps < 1.0 {
        return Err(format!(
            "Throughput too low: {:.2} Gbits/sec (expected > 1.0)",
            throughput_gbps
        ));
    }

    Ok(())
}
```

### Monitoring System

```rust
use rperf3::{RperfClient, RperfConfig};
use tokio::time::{interval, Duration};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut interval = interval(Duration::from_secs(300)); // Every 5 minutes

    loop {
        interval.tick().await;

        let config = RperfConfig::default()
            .with_host("production-server.local".to_string())
            .with_duration(10);

        let client = RperfClient::new(config);

        match client.run().await {
            Ok(result) => {
                // Send to monitoring system
                send_metric("network.throughput", result.gigabits_per_second()).await;
            }
            Err(e) => {
                eprintln!("Network test failed: {}", e);
                send_alert("network_test_failure", &e.to_string()).await;
            }
        }
    }
}

async fn send_metric(name: &str, value: f64) {
    // Implementation for your monitoring system
}

async fn send_alert(alert_type: &str, message: &str) {
    // Implementation for your alerting system
}
```

### Custom Test Framework

```rust
use rperf3::{RperfClient, RperfConfig};

struct NetworkTest {
    name: String,
    config: RperfConfig,
    min_throughput_gbps: f64,
}

impl NetworkTest {
    async fn run(&self) -> Result<(), String> {
        println!("Running test: {}", self.name);

        let client = RperfClient::new(self.config.clone());
        let result = client.run().await
            .map_err(|e| format!("{}: {}", self.name, e))?;

        let throughput = result.gigabits_per_second();
        println!("{}: {:.2} Gbits/sec", self.name, throughput);

        if throughput < self.min_throughput_gbps {
            return Err(format!(
                "{}: Throughput {:.2} < {:.2} Gbits/sec",
                self.name, throughput, self.min_throughput_gbps
            ));
        }

        Ok(())
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let tests = vec![
        NetworkTest {
            name: "Local Network".to_string(),
            config: RperfConfig::default()
                .with_host("192.168.1.100".to_string())
                .with_duration(10),
            min_throughput_gbps: 1.0,
        },
        NetworkTest {
            name: "WAN Connection".to_string(),
            config: RperfConfig::default()
                .with_host("remote.example.com".to_string())
                .with_duration(30),
            min_throughput_gbps: 0.1,
        },
    ];

    let mut passed = 0;
    let mut failed = 0;

    for test in tests {
        match test.run().await {
            Ok(_) => passed += 1,
            Err(e) => {
                eprintln!("FAILED: {}", e);
                failed += 1;
            }
        }
    }

    println!("\nResults: {} passed, {} failed", passed, failed);

    if failed > 0 {
        std::process::exit(1);
    }

    Ok(())
}
```

## Thread Safety

All types are `Send` and `Sync`, allowing safe use across async tasks:

```rust
use rperf3::{RperfClient, RperfConfig};
use tokio::task;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let handles: Vec<_> = (0..4)
        .map(|i| {
            task::spawn(async move {
                let config = RperfConfig::default()
                    .with_host("192.168.1.100".to_string())
                    .with_port(5199 + i);

                let client = RperfClient::new(config);
                client.run().await
            })
        })
        .collect();

    for handle in handles {
        match handle.await? {
            Ok(result) => {
                println!("Test completed: {:.2} Gbits/sec", 
                         result.gigabits_per_second());
            }
            Err(e) => {
                eprintln!("Test failed: {}", e);
            }
        }
    }

    Ok(())
}
```

## Documentation

Generate and view full API documentation:

```bash
cargo doc --open
```

## See Also

- [Getting Started](Getting-Started) - CLI usage guide
- [Usage Examples](Usage-Examples) - Command-line examples
- [Understanding Output](Understanding-Output) - Interpreting results
