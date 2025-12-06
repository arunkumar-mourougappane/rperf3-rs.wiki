# FAQ (Frequently Asked Questions)

Common questions about rperf3-rs.

## General Questions

### What is rperf3-rs?

rperf3-rs is a network performance measurement tool written in Rust. It measures the maximum achievable bandwidth between two network endpoints using TCP or UDP protocols.

### How is it different from iperf3?

**Similarities:**
- Compatible output format
- Same testing methodology
- TCP and UDP support

**Differences:**
- **Written in Rust**: Memory-safe, no garbage collection
- **Library usage**: Can be embedded in Rust applications
- **Modern architecture**: Built on Tokio async runtime
- **Active development**: New features and optimizations

### Is it compatible with iperf3?

The output format is iperf3-compatible, making it easy to transition. However, rperf3-rs cannot communicate with iperf3 servers/clients as they use different wire protocols.

### Which should I use: rperf3-rs or iperf3?

**Use rperf3-rs if:**
- You want memory safety guarantees
- You need a Rust library for network testing
- You prefer modern async architecture
- You want active development

**Use iperf3 if:**
- You need exact protocol compatibility
- You have existing iperf3 infrastructure
- You need features not yet in rperf3-rs

### Is it stable for production use?

Version 0.5.0 is stable for most use cases. It's actively developed with comprehensive testing. Report any issues on GitHub.

## Installation and Setup

### What are the system requirements?

**Minimum:**
- Rust 1.70.0 or later
- 512 MB RAM
- Any modern CPU

**Recommended for high-speed testing:**
- Multi-core CPU (4+ cores)
- 2+ GB RAM
- 10 Gbps+ network interface

### Do I need to install anything besides Rust?

No. All dependencies are managed by Cargo. Simply:

```bash
cargo build --release
```

### Can I install it system-wide?

Yes:

```bash
cargo install --path .
```

The binary will be in `~/.cargo/bin/rperf3`.

### How do I update to the latest version?

```bash
cd rperf3-rs
git pull
cargo build --release
```

Or if installed via cargo:

```bash
cargo install --path . --force
```

## Usage Questions

### Do I need to run server and client?

Yes. Like iperf3, rperf3-rs requires:

1. **Server** on one machine: `rperf3 --server`
2. **Client** on another: `rperf3 --client <server_ip>`

For localhost testing, run both in separate terminals.

### What's the default port?

Port **5199** (TCP and UDP), same as iperf3.

Change with `--port`:

```bash
rperf3 --server --port 8080
```

### How long does a test run?

Default is **10 seconds**.

Change with `--time`:

```bash
rperf3 --client 192.168.1.100 --time 30
```

### What does "sender" and "receiver" mean?

- **sender**: The side transmitting data
- **receiver**: The side receiving data

In **normal mode**: Client is sender, server is receiver
In **reverse mode** (`--reverse`): Server is sender, client is receiver

### How do I test upload vs download speed?

**Download speed** (client receives):
```bash
rperf3 --client SERVER_IP --reverse
```

**Upload speed** (client sends):
```bash
rperf3 --client SERVER_IP
```

### What's the difference between TCP and UDP testing?

**TCP**:
- Reliable, ordered delivery
- Congestion control
- Shows retransmissions and congestion window
- Best for testing actual throughput

**UDP**:
- Best-effort delivery, no retransmissions
- No congestion control
- Shows packet loss and jitter
- Requires bandwidth limit (`--bandwidth`)
- Best for testing network quality

### Why does UDP require bandwidth limit?

UDP has no built-in congestion control. Without a limit, it would:
- Flood the network
- Cause packet loss
- Potentially crash network equipment

Always set `--bandwidth`:

```bash
rperf3 --client SERVER_IP --udp --bandwidth 100M
```

## Performance Questions

### What throughput can I expect?

**Localhost**: 25-30 Gbps on modern hardware

**1 Gbps Ethernet**: ~940 Mbps (overhead reduces theoretical 1000 Mbps)

**10 Gbps Ethernet**: ~9.4 Gbps single stream, higher with parallel streams

**WAN**: Depends on latency, loss, and bandwidth-delay product

### Why am I not getting line speed?

Common reasons:

1. **CPU bottleneck**: Check CPU usage during test
2. **Single stream limitation**: Try `--parallel 4`
3. **TCP buffer size**: May need tuning for high-latency links
4. **Hardware limitations**: Check NIC speed with `ethtool`
5. **Network congestion**: Other traffic competing
6. **Debug build**: Use `cargo build --release`

See [Performance Tips](Performance-Tips) for optimization.

### How many parallel streams should I use?

**Guidelines:**
- **< 1 Gbps**: 1 stream sufficient
- **1-10 Gbps**: 2-4 streams
- **10+ Gbps**: 4-8 streams
- **40+ Gbps**: 8-16 streams

Example:
```bash
rperf3 --client 192.168.1.100 --parallel 4
```

### Why do I see retransmissions?

Retransmissions indicate:
- Packet loss
- Network congestion
- Faulty hardware
- Buffer overflows

**Normal**: 0-1% retransmissions
**Concerning**: > 5% retransmissions

Investigate with [Troubleshooting](Troubleshooting) guide.

## TCP Metrics

### What is Cwnd (Congestion Window)?

The congestion window is the amount of data TCP can send without acknowledgment. Larger values allow higher throughput.

**Typical values:**
- **100-500 KBytes**: Small or congested network
- **500-1500 KBytes**: Good high-speed connection
- **> 1500 KBytes**: Excellent high-bandwidth, low-latency link

### What do retransmissions mean?

Retransmissions occur when:
- Packets are lost
- Acknowledgments don't arrive in time
- Network is congested

**Zero retransmissions**: Excellent network quality
**Occasional retransmissions**: Normal on most networks
**Frequent retransmissions**: Network problem needs investigation

### Why does Cwnd fluctuate?

TCP dynamically adjusts congestion window based on:
- Network conditions
- Packet loss
- Acknowledgment timing
- Congestion control algorithm

Stable Cwnd indicates stable network. Fluctuating Cwnd suggests variable conditions.

## UDP Metrics

### What is jitter?

Jitter measures variation in packet arrival times. Per RFC 3550, it indicates network stability.

**Interpreting jitter:**
- **< 1 ms**: Excellent
- **1-5 ms**: Good
- **5-20 ms**: Acceptable for many applications
- **> 20 ms**: Problematic for real-time applications

### What's an acceptable packet loss rate?

Depends on application:

- **Data transfer**: < 1%
- **VoIP**: < 1%
- **Video streaming**: < 0.5%
- **Real-time gaming**: < 0.1%

Any consistent loss > 0% indicates network issue.

### Why is my UDP throughput lower than requested?

Causes:
- Network cannot sustain requested bandwidth
- CPU limitation
- Buffer overflows
- Packet loss causing effective reduction

Check output for packet loss percentage.

## Output Questions

### How do I save results to a file?

**Text output:**
```bash
rperf3 --client 192.168.1.100 > results.txt
```

**JSON output:**
```bash
rperf3 --client 192.168.1.100 --json > results.json
```

### How do I parse JSON output?

Use `jq`:

```bash
# Get final throughput
rperf3 --client 192.168.1.100 --json | jq '.end.sum_sent.bits_per_second'

# Get all interval bitrates
rperf3 --client 192.168.1.100 --json | jq '.intervals[].sum.bits_per_second'

# Pretty print
rperf3 --client 192.168.1.100 --json | jq .
```

### What does the summary line show?

The final line shows cumulative statistics for the entire test:

```
[  5] 0.00-10.00 sec     28.92 GBytes   24.84 Gbits/sec       0   sender
```

- **0.00-10.00 sec**: Total test duration
- **28.92 GBytes**: Total data transferred
- **24.84 Gbits/sec**: Average throughput
- **0**: Total retransmissions (TCP only)
- **sender**: This is the sending side

### How often are interval reports shown?

Default is every **1 second**.

Change with `--interval`:

```bash
rperf3 --client 192.168.1.100 --interval 0.5  # Every 0.5 seconds
rperf3 --client 192.168.1.100 --interval 2    # Every 2 seconds
```

## Network Configuration

### Can I test through a firewall?

Yes, but ensure firewall allows:
- **TCP port 5199** (or custom port)
- **UDP port 5199** (for UDP tests)

See [Troubleshooting](Troubleshooting) for firewall configuration.

### Can I test over the Internet?

Yes, but considerations:
- Ensure server is accessible (not behind NAT without port forwarding)
- WAN factors affect results (latency, loss, routing)
- Security: server is publicly accessible
- Bandwidth: ISP limits apply

### Can I bind to a specific interface?

Yes:

```bash
rperf3 --server --bind 192.168.1.100
```

This forces server to listen only on that interface.

### Does it support IPv6?

Yes, use IPv6 addresses:

```bash
rperf3 --client fe80::1
rperf3 --client 2001:db8::1
```

## Library Usage

### Can I use rperf3-rs as a library?

Yes! It's designed to be embedded in Rust applications:

```rust
use rperf3::{RperfClient, RperfConfig};

let config = RperfConfig::default()
    .with_host("192.168.1.100".to_string())
    .with_duration(10);

let client = RperfClient::new(config);
let result = client.run().await?;
```

See [Library API](Library-API) documentation.

### Is there a C API or bindings for other languages?

Not currently. Open an issue on GitHub if you need this functionality.

### Can I get callbacks during the test?

Yes, use the callback API:

```rust
client.on_interval(|stats| {
    println!("Current: {:.2} Mbits/sec", stats.mbits_per_second());
});
```

## Troubleshooting

### Why can't I connect to the server?

Common causes:
- Server not running
- Wrong IP address or port
- Firewall blocking
- Network unreachable

See [Troubleshooting](Troubleshooting) connection issues.

### Why is performance lower than expected?

Check:
- Link speed: `ethtool eth0`
- CPU usage: `top`
- Build type: Use `--release` build
- Parallel streams: Try `--parallel 4`
- System tuning: See [Performance Tips](Performance-Tips)

### How do I enable debug logging?

Build debug version and set log level:

```bash
cargo build
RUST_LOG=debug ./target/debug/rperf3 --client 192.168.1.100
```

Levels: `error`, `warn`, `info`, `debug`, `trace`

### Where do I report bugs?

Open an issue on GitHub with:
- Version information
- Command used
- Expected vs actual behavior
- System information

## Advanced Topics

### Can I test to multiple servers simultaneously?

Not directly, but you can run multiple instances:

```bash
# Terminal 1
rperf3 --client server1.example.com --port 5199

# Terminal 2
rperf3 --client server2.example.com --port 5200
```

Or use the library API with async tasks.

### Can I customize the stream ID?

Not currently. Default is ID 5 (matching iperf3). Open an issue if you need this.

### Can I test with specific packet sizes?

Not currently supported. Default TCP MSS and UDP packet sizes are used. Open an issue if needed.

### Does it support bandwidth limiting for TCP?

Not currently. TCP naturally finds maximum throughput. For throttling, use external tools like `tc` (traffic control) on Linux.

### Can I run continuous tests?

Run in a loop:

```bash
while true; do
    rperf3 --client 192.168.1.100
    sleep 10
done
```

Or use as a library with periodic scheduling.

## Comparison Questions

### rperf3-rs vs iperf3?

See "Is it compatible with iperf3?" above.

### rperf3-rs vs iperf2?

iperf2 is older and less featured. rperf3-rs is more similar to iperf3 with modern architecture.

### rperf3-rs vs speedtest.net?

Different use cases:

**rperf3-rs**: Tests point-to-point network performance between two endpoints you control

**speedtest.net**: Tests your Internet connection speed to various public servers

## Contributing

### How can I contribute?

- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation
- Share use cases

See CONTRIBUTING.md in the repository.

### Is it open source?

Yes, dual-licensed under MIT and Apache 2.0.

## See Also

- [Getting Started](Getting-Started) - Installation and first test
- [Usage Examples](Usage-Examples) - Common scenarios
- [Performance Tips](Performance-Tips) - Optimization guide
- [Troubleshooting](Troubleshooting) - Problem solving
- [Understanding Output](Understanding-Output) - Interpreting results
