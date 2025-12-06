# Usage Examples

Common scenarios and use cases for rperf3-rs.

## Local Testing

### Localhost TCP Test

Test your network stack without network hardware:

```bash
# Terminal 1 - Start server
rperf3 --server

# Terminal 2 - Run client
rperf3 --client 127.0.0.1
```

Expected throughput: 25-30 Gbps on modern hardware.

### Localhost UDP Test

```bash
# Terminal 1
rperf3 --server

# Terminal 2
rperf3 --client 127.0.0.1 --udp --bandwidth 10G
```

## Network Testing

### Basic Bandwidth Test

Measure TCP throughput between two machines:

```bash
# On server (192.168.1.100)
rperf3 --server

# On client
rperf3 --client 192.168.1.100
```

### Upload Speed Test

Use reverse mode to test upload speed from client's perspective:

```bash
# Server sends, client receives
rperf3 --client 192.168.1.100 --reverse
```

### Download Speed Test

Normal mode tests download speed:

```bash
# Client sends, server receives (client sees "sender" throughput)
rperf3 --client 192.168.1.100
```

## UDP Testing

### QoS Testing

Test Quality of Service with UDP at different bandwidths:

```bash
# Test at 10 Mbps
rperf3 --client 192.168.1.100 --udp --bandwidth 10M

# Test at 100 Mbps
rperf3 --client 192.168.1.100 --udp --bandwidth 100M

# Test at 1 Gbps
rperf3 --client 192.168.1.100 --udp --bandwidth 1G
```

### Packet Loss Detection

Long-running UDP test to detect packet loss:

```bash
rperf3 --client 192.168.1.100 --udp --bandwidth 100M --time 300 --interval 1
```

Monitor the summary for loss percentage and jitter.

### UDP Saturation Test

Find maximum UDP throughput:

```bash
# Start with high bandwidth and observe actual throughput
rperf3 --client 192.168.1.100 --udp --bandwidth 10G --time 30
```

Compare target vs actual bandwidth in output.

## Advanced Scenarios

### Multiple Parallel Streams

Test aggregate throughput with multiple connections:

```bash
# 4 parallel TCP streams
rperf3 --client 192.168.1.100 --parallel 4

# 8 parallel streams with custom duration
rperf3 --client 192.168.1.100 --parallel 8 --time 30
```

### High-Frequency Monitoring

Real-time monitoring with 0.1 second intervals:

```bash
rperf3 --client 192.168.1.100 --interval 0.1 --time 10
```

### Custom Port Testing

Test through firewalls on specific ports:

```bash
# Server on port 8080
rperf3 --server --port 8080

# Client connecting to port 8080
rperf3 --client 192.168.1.100 --port 8080
```

### Interface-Specific Testing

Bind to specific network interface:

```bash
# Server bound to 10.0.0.5
rperf3 --server --bind 10.0.0.5

# Client connecting to that interface
rperf3 --client 10.0.0.5
```

## Automation and Scripting

### JSON Output for Parsing

Get structured output for scripts:

```bash
rperf3 --client 192.168.1.100 --json > results.json
```

Parse with `jq`:

```bash
rperf3 --client 192.168.1.100 --json | jq '.end.sum_sent.bits_per_second'
```

### Batch Testing Script

```bash
#!/bin/bash
SERVER="192.168.1.100"

for bandwidth in 10M 50M 100M 500M 1G; do
    echo "Testing UDP at $bandwidth"
    rperf3 --client $SERVER --udp --bandwidth $bandwidth --json > "udp_${bandwidth}.json"
    sleep 2
done
```

### Continuous Monitoring

```bash
#!/bin/bash
while true; do
    echo "=== $(date) ==="
    rperf3 --client 192.168.1.100 --time 10
    sleep 30
done
```

## Firewall and Security

### Testing Through NAT

From client behind NAT to public server:

```bash
# Server with public IP
rperf3 --server --port 5199

# Client behind NAT
rperf3 --client PUBLIC_IP --port 5199
```

### Testing Specific Interfaces

Force IPv4:

```bash
rperf3 --client 192.168.1.100  # IPv4 address
```

Force IPv6:

```bash
rperf3 --client fe80::1  # IPv6 address
```

## Performance Validation

### Baseline Performance

Establish baseline on known-good network:

```bash
# Run multiple times and average
for i in {1..5}; do
    echo "Run $i:"
    rperf3 --client 192.168.1.100 --time 30
    sleep 10
done
```

### Before/After Comparison

```bash
# Before network changes
rperf3 --client 192.168.1.100 --json > before.json

# ... make network changes ...

# After network changes
rperf3 --client 192.168.1.100 --json > after.json

# Compare results
diff <(jq '.end.sum_sent.bits_per_second' before.json) \
     <(jq '.end.sum_sent.bits_per_second' after.json)
```

### Peak Hours Testing

```bash
#!/bin/bash
# Test during business hours vs off-hours
HOUR=$(date +%H)

if [ $HOUR -ge 9 ] && [ $HOUR -le 17 ]; then
    LABEL="business_hours"
else
    LABEL="off_hours"
fi

rperf3 --client 192.168.1.100 --json > "test_${LABEL}_$(date +%Y%m%d_%H%M).json"
```

## Troubleshooting Tests

### Connection Issues

Test basic connectivity:

```bash
# Short test to verify connection works
rperf3 --client 192.168.1.100 --time 5
```

### Port Availability

Test on different ports:

```bash
# Try default port
rperf3 --server --port 5199 &
PID=$!

# If fails, try alternative
kill $PID 2>/dev/null
rperf3 --server --port 8080
```

### Network Congestion

Test with varying durations to observe patterns:

```bash
# Short burst
rperf3 --client 192.168.1.100 --time 5

# Medium duration
rperf3 --client 192.168.1.100 --time 30

# Long duration to observe congestion
rperf3 --client 192.168.1.100 --time 300 --interval 5
```

## See Also

- [Command Reference](Command-Reference) - Complete option documentation
- [Understanding Output](Understanding-Output) - Interpreting results
- [Performance Tips](Performance-Tips) - Optimization strategies
- [Troubleshooting](Troubleshooting) - Common problems and solutions
