# Command Reference

Complete reference for all rperf3-rs command-line options.

## Synopsis

```
rperf3 [OPTIONS]
```

## Global Options

### Mode Selection

| Option | Short | Description |
|--------|-------|-------------|
| `--server` | `-s` | Run in server mode |
| `--client <HOST>` | `-c <HOST>` | Run in client mode, connecting to HOST |

**Note**: You must specify either `--server` or `--client`.

### Connection Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--port <PORT>` | `-p <PORT>` | Port number to listen on or connect to | 5199 |
| `--bind <ADDR>` | `-B <ADDR>` | Bind to specific interface address | All interfaces |

### Protocol Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--udp` | `-u` | Use UDP instead of TCP | TCP |
| `--bandwidth <BW>` | `-b <BW>` | Target bandwidth (UDP mode only) | 1 Mbit/sec |

### Test Duration

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--time <SEC>` | `-t <SEC>` | Time in seconds to transmit | 10 seconds |
| `--interval <SEC>` | `-i <SEC>` | Interval between periodic reports | 1 second |

### Transfer Direction

| Option | Short | Description |
|--------|-------|-------------|
| `--reverse` | `-R` | Run in reverse mode (server sends) |

### Parallel Testing

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--parallel <NUM>` | `-P <NUM>` | Number of parallel streams | 1 |

### Output Options

| Option | Short | Description |
|--------|-------|-------------|
| `--json` | `-J` | Output in JSON format |

### Other Options

| Option | Short | Description |
|--------|-------|-------------|
| `--help` | `-h` | Display help information |
| `--version` | `-V` | Display version information |

## Bandwidth Notation

When specifying bandwidth with `--bandwidth` or `-b`, you can use suffixes:

- **K**: Kilobits per second (1,000 bits/sec)
- **M**: Megabits per second (1,000,000 bits/sec)
- **G**: Gigabits per second (1,000,000,000 bits/sec)

**Examples:**
- `100K` = 100 Kbits/sec
- `10M` = 10 Mbits/sec
- `1G` = 1 Gbit/sec

Without a suffix, the value is treated as bits per second.

## Examples

### Basic Server

Start a server on default port (5199):

```bash
rperf3 --server
```

### Basic Client

Connect to server at 192.168.1.100:

```bash
rperf3 --client 192.168.1.100
```

### Custom Port

Server and client on port 8080:

```bash
# Server
rperf3 --server --port 8080

# Client
rperf3 --client 192.168.1.100 --port 8080
```

### UDP Test with Bandwidth Limit

Test UDP at 100 Mbps:

```bash
# Server
rperf3 --server

# Client
rperf3 --client 192.168.1.100 --udp --bandwidth 100M
```

### Reverse Mode

Server sends data to client:

```bash
# Server
rperf3 --server

# Client
rperf3 --client 192.168.1.100 --reverse
```

### Parallel Streams

Test with 4 parallel TCP connections:

```bash
# Server
rperf3 --server

# Client
rperf3 --client 192.168.1.100 --parallel 4
```

### Custom Test Duration

Run test for 60 seconds:

```bash
rperf3 --client 192.168.1.100 --time 60
```

### Interval Reporting

Report every 0.5 seconds:

```bash
rperf3 --client 192.168.1.100 --interval 0.5
```

### JSON Output

Get machine-readable output:

```bash
rperf3 --client 192.168.1.100 --json
```

### Bind to Specific Interface

Server listening on specific interface:

```bash
rperf3 --server --bind 192.168.1.100
```

### Combined Options

Long duration UDP test with custom bandwidth and interval:

```bash
rperf3 --client 192.168.1.100 --udp --bandwidth 500M --time 30 --interval 0.5
```

## Exit Codes

- **0**: Success
- **Non-zero**: Error occurred (check error message)

## See Also

- [Usage Examples](Usage-Examples) - Common use cases
- [Understanding Output](Understanding-Output) - Interpreting results
- [Troubleshooting](Troubleshooting) - Common issues
