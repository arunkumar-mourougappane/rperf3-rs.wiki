# rperf3-rs Wiki

Welcome to the rperf3-rs wiki! This documentation provides comprehensive guidance on using rperf3-rs, a high-performance network throughput measurement tool written in Rust.

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and basic usage
- **[Command Reference](Command-Reference)** - Complete CLI documentation
- **[Usage Examples](Usage-Examples)** - Common use cases and patterns
- **[Library API](Library-API)** - Using rperf3-rs as a Rust library
- **[Understanding Output](Understanding-Output)** - Interpreting test results
- **[Performance Tips](Performance-Tips)** - Optimizing for maximum throughput
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## What is rperf3-rs?

rperf3-rs is a modern network performance measurement tool that measures the maximum achievable bandwidth between two network endpoints. Built from the ground up in Rust, it provides:

- **Memory Safety**: Rust's ownership system eliminates entire classes of bugs
- **High Performance**: 25-30 Gbps throughput on localhost tests
- **Modern Architecture**: Built on Tokio's async runtime
- **Full Featured**: TCP/UDP testing, bandwidth limiting, real-time metrics
- **Developer Friendly**: Use as CLI tool or embed as a library

## Key Features

### Protocol Support

- **TCP Testing**: Reliable, ordered data transfer with congestion control
- **UDP Testing**: Best-effort delivery with configurable bandwidth limits

### Metrics and Statistics

- **TCP Metrics**: Throughput, retransmits, congestion window (cwnd)
- **UDP Metrics**: Packet loss, jitter (RFC 3550), out-of-order detection
- **Interval Reporting**: Real-time statistics with configurable intervals

### Testing Modes

- **Normal Mode**: Client sends data to server
- **Reverse Mode**: Server sends data to client (useful for upload testing)
- **Parallel Streams**: Multiple concurrent connections for aggregate testing

### Output Formats

- **Human-Readable**: iperf3-compatible formatted output with proper alignment
- **JSON**: Machine-readable output for automation and integration

## Getting Help

- Check the [FAQ](FAQ) for common questions
- Review [Troubleshooting](Troubleshooting) for solutions to common issues
- Browse [Usage Examples](Usage-Examples) for practical scenarios
- See the [Command Reference](Command-Reference) for complete documentation

## Contributing

Contributions are welcome! Please check the main repository for contribution guidelines.

## License

rperf3-rs is dual-licensed under MIT and Apache 2.0.
