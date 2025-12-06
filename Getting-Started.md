# Getting Started with rperf3-rs

This guide will help you install and run your first network performance tests with rperf3-rs.

## Installation

### Prerequisites

- **Rust toolchain**: 1.70 or later (uses Rust 2021 edition)
- **Cargo**: Comes with Rust installation

### Building from Source

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/rperf3-rs.git
cd rperf3-rs
```

2. Build the release version:

```bash
cargo build --release
```

3. The binary will be available at `./target/release/rperf3`

4. (Optional) Install system-wide:

```bash
cargo install --path .
```

### Quick Install

If the project is published on crates.io:

```bash
cargo install rperf3-rs
```

## Your First Test

### Basic TCP Test

The simplest test requires two machines (or two terminals on the same machine):

**On the server machine:**

```bash
rperf3 --server
# or use the short alias:
rperf3 s
```

The server will start listening on port 5199 (default).

**On the client machine:**

```bash
rperf3 --client 192.168.1.100
# or use the short alias:
rperf3 c 192.168.1.100
```

Replace `192.168.1.100` with your server's IP address. For localhost testing, use `127.0.0.1`.

### Example Output

Client output will show:

```
[ ID] Interval           Transfer        Bitrate            Retr  Cwnd
[  5] 0.00-1.00 sec       2.92 GBytes   25.09 Gbits/sec       0   1215 KBytes
[  5] 1.00-2.00 sec       2.85 GBytes   24.49 Gbits/sec       0   1215 KBytes
[  5] 2.00-3.00 sec       2.89 GBytes   24.82 Gbits/sec       0   1215 KBytes
...
[  5] 0.00-10.00 sec     28.92 GBytes   24.84 Gbits/sec       0   sender
```

## Basic Usage Patterns

### UDP Testing

Test UDP performance with a 100 Mbps bandwidth limit:

```bash
# Server
rperf3 --server

# Client
rperf3 --client 192.168.1.100 --udp --bandwidth 100M
```

### Custom Port

Use a different port:

```bash
# Server
rperf3 --server --port 8080

# Client
rperf3 --client 192.168.1.100 --port 8080
```

### Custom Duration

Run test for 30 seconds (default is 10):

```bash
rperf3 --client 192.168.1.100 --time 30
```

### Interval Reporting

Change reporting interval to 0.5 seconds:

```bash
rperf3 --client 192.168.1.100 --interval 0.5
```

### Reverse Mode

Have the server send data to client (useful for upload tests):

```bash
rperf3 --client 192.168.1.100 --reverse
```

### JSON Output

Get machine-readable output:

```bash
rperf3 --client 192.168.1.100 --json
```

## What's Next?

- See [Usage Examples](Usage-Examples) for more complex scenarios
- Check [Command Reference](Command-Reference) for all available options
- Learn about [Understanding Output](Understanding-Output) to interpret metrics
- Review [Performance Tips](Performance-Tips) for optimal throughput
