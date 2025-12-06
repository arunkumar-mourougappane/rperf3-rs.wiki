# Troubleshooting

Common issues and solutions when using rperf3-rs.

## Connection Issues

### Cannot Connect to Server

**Error**: Connection refused or timeout

**Causes:**
- Server not running
- Wrong IP address or port
- Firewall blocking connection
- Network unreachable

**Solutions:**

1. **Verify server is running**:
   ```bash
   # On server machine, check if process is running
   ps aux | grep rperf3
   ```

2. **Check server is listening**:
   ```bash
   # Verify port is open
   ss -tlnp | grep 5199
   ```

3. **Test basic connectivity**:
   ```bash
   # Ping the server
   ping 192.168.1.100
   
   # Test port connectivity
   telnet 192.168.1.100 5199
   # or
   nc -zv 192.168.1.100 5199
   ```

4. **Check firewall rules**:
   ```bash
   # Ubuntu/Debian
   sudo ufw status
   sudo ufw allow 5199/tcp
   sudo ufw allow 5199/udp
   
   # RHEL/CentOS
   sudo firewall-cmd --list-all
   sudo firewall-cmd --add-port=5199/tcp --permanent
   sudo firewall-cmd --add-port=5199/udp --permanent
   sudo firewall-cmd --reload
   ```

5. **Try different port**:
   ```bash
   # Server
   rperf3 --server --port 8080
   
   # Client
   rperf3 --client 192.168.1.100 --port 8080
   ```

### Connection Drops During Test

**Error**: Test terminates unexpectedly

**Causes:**
- Network instability
- Idle timeout
- Server/client crash
- Resource exhaustion

**Solutions:**

1. **Check network stability**:
   ```bash
   # Run ping test in parallel
   ping -i 0.2 192.168.1.100 &
   rperf3 --client 192.168.1.100
   ```

2. **Reduce test duration**:
   ```bash
   # Try shorter test
   rperf3 --client 192.168.1.100 --time 10
   ```

3. **Check system resources**:
   ```bash
   # Monitor during test
   top
   free -h
   df -h
   ```

4. **Check system logs**:
   ```bash
   # Linux
   journalctl -xe
   dmesg | tail -n 50
   ```

## Performance Issues

### Lower Than Expected Throughput

**Problem**: Getting 100 Mbps on gigabit network

**Solutions:**

1. **Check link speed**:
   ```bash
   ethtool eth0 | grep Speed
   ```
   
   If showing 100 Mbps, may be auto-negotiation issue:
   ```bash
   sudo ethtool -s eth0 speed 1000 duplex full
   ```

2. **Try parallel streams**:
   ```bash
   rperf3 --client 192.168.1.100 --parallel 4
   ```

3. **Check CPU usage**:
   ```bash
   # If CPU at 100%, you're CPU-bound
   top
   ```

4. **Tune TCP buffers** (see [Performance Tips](Performance-Tips))

5. **Build release version**:
   ```bash
   cargo build --release
   ./target/release/rperf3 --client 192.168.1.100
   ```

### High Retransmissions

**Problem**: Seeing many retransmissions in output

```
[  5] 0.00-1.00 sec       125 MBytes    1.05 Gbits/sec      47    512 KBytes
```

**Causes:**
- Packet loss
- Network congestion
- Faulty hardware
- Buffer overflow

**Solutions:**

1. **Check for packet loss**:
   ```bash
   # Run UDP test to see loss percentage
   rperf3 --client 192.168.1.100 --udp --bandwidth 100M
   ```

2. **Check interface statistics**:
   ```bash
   ip -s link show eth0
   netstat -i
   ```

3. **Test different path**:
   ```bash
   # Try reverse mode
   rperf3 --client 192.168.1.100 --reverse
   ```

4. **Check hardware**:
   ```bash
   # Look for errors
   ethtool -S eth0 | grep -i error
   ```

### Variable Performance

**Problem**: Throughput fluctuates significantly

**Solutions:**

1. **Increase test duration**:
   ```bash
   rperf3 --client 192.168.1.100 --time 60
   ```

2. **Check for competing traffic**:
   ```bash
   # Monitor interface
   iftop -i eth0
   
   # Check active connections
   ss -tunap
   ```

3. **Test during off-peak hours**

4. **Monitor system resources**:
   ```bash
   # Watch for thermal throttling
   sensors
   
   # Check CPU frequency
   watch -n 1 "cat /proc/cpuinfo | grep MHz"
   ```

## UDP Issues

### High Packet Loss

**Problem**: UDP tests show significant loss

```
[  5] 0.00-1.00 sec        11.9 MBytes    99.8 Mbits/sec    5.234 ms  432/8512 (5.1%)
```

**Solutions:**

1. **Reduce bandwidth**:
   ```bash
   rperf3 --client 192.168.1.100 --udp --bandwidth 50M
   ```

2. **Increase buffer sizes**:
   ```bash
   sudo sysctl -w net.core.rmem_default=26214400
   sudo sysctl -w net.core.rmem_max=26214400
   ```

3. **Check UDP buffer drops**:
   ```bash
   netstat -su | grep -i "receive errors"
   ```

4. **Monitor receive queue**:
   ```bash
   ss -ulnp | grep 5199
   ```

### High Jitter

**Problem**: UDP jitter > 1 ms consistently

**Causes:**
- Network congestion
- Queuing delays
- Competing traffic
- Hardware issues

**Solutions:**

1. **Test with lower bandwidth**
2. **Check network path**:
   ```bash
   mtr 192.168.1.100
   traceroute 192.168.1.100
   ```
3. **Test during quiet period**
4. **Check QoS settings** on network equipment

### Actual Bandwidth Much Lower Than Target

**Problem**: Requested 1 Gbps, getting 100 Mbps

**Causes:**
- Network limitation
- Incorrect bandwidth notation
- CPU limitation

**Solutions:**

1. **Verify bandwidth notation**:
   ```bash
   # Correct: 1G = 1 Gbit/sec
   rperf3 --client 192.168.1.100 --udp --bandwidth 1G
   
   # Not: 1000000000 (bits per second)
   ```

2. **Check network capacity** with TCP test first

3. **Increase gradually**:
   ```bash
   rperf3 --client 192.168.1.100 --udp --bandwidth 100M
   rperf3 --client 192.168.1.100 --udp --bandwidth 500M
   rperf3 --client 192.168.1.100 --udp --bandwidth 1G
   ```

## Build and Installation Issues

### Cargo Build Fails

**Error**: Compilation errors

**Solutions:**

1. **Update Rust**:
   ```bash
   rustup update stable
   ```

2. **Check Rust version**:
   ```bash
   rustc --version
   # Should be 1.70.0 or later
   ```

3. **Clean and rebuild**:
   ```bash
   cargo clean
   cargo build --release
   ```

4. **Check dependencies**:
   ```bash
   cargo update
   ```

### Cannot Find Binary After Build

**Problem**: Binary not in expected location

**Solution:**

```bash
# Debug build
./target/debug/rperf3 --version

# Release build
./target/release/rperf3 --version

# Add to PATH
export PATH="$PATH:$(pwd)/target/release"

# Or install system-wide
cargo install --path .
```

## Output Issues

### No Output or Hangs

**Problem**: Program runs but produces no output

**Solutions:**

1. **Check if server/client mode specified**:
   ```bash
   # Must specify mode
   rperf3 --server  # or --client HOST
   ```

2. **Verify not waiting for server**:
   ```bash
   # Client hangs if server not running
   # Start server first
   ```

3. **Check for deadlock** (rare):
   ```bash
   # Force quit and restart
   pkill -9 rperf3
   ```

### JSON Output Malformed

**Problem**: Cannot parse JSON output

**Solutions:**

1. **Redirect stderr separately**:
   ```bash
   rperf3 --client 192.168.1.100 --json 2>/dev/null
   ```

2. **Validate JSON**:
   ```bash
   rperf3 --client 192.168.1.100 --json | jq .
   ```

3. **Check for debug logs** in JSON (shouldn't happen in release build)

## Platform-Specific Issues

### Linux: Permission Denied for Ports < 1024

**Problem**: Cannot bind to port 80, 443, etc.

**Solutions:**

1. **Use unprivileged port** (> 1024):
   ```bash
   rperf3 --server --port 5199
   ```

2. **Run with sudo** (not recommended for testing):
   ```bash
   sudo rperf3 --server --port 80
   ```

3. **Set capability**:
   ```bash
   sudo setcap cap_net_bind_service=+ep ./target/release/rperf3
   ./target/release/rperf3 --server --port 80
   ```

### macOS: Security Warning

**Problem**: "rperf3 cannot be opened because it is from an unidentified developer"

**Solutions:**

1. **Allow in System Preferences**:
   - System Preferences → Security & Privacy → General
   - Click "Allow Anyway"

2. **Build from source** (automatically trusted)

### Windows: Firewall Prompt

**Problem**: Windows Firewall blocks connection

**Solutions:**

1. **Allow in firewall prompt** when first running

2. **Add rule manually**:
   - Windows Defender Firewall → Advanced settings
   - Inbound Rules → New Rule
   - Allow port 5199 for TCP and UDP

## Common Error Messages

### "Address already in use"

**Cause**: Port already occupied

**Solution:**

```bash
# Find process using port
ss -tlnp | grep 5199

# Kill process
kill <PID>

# Or use different port
rperf3 --server --port 5200
```

### "Connection reset by peer"

**Cause**: Server terminated unexpectedly

**Solutions:**

1. Check server logs for errors
2. Ensure server has sufficient resources
3. Try with shorter test duration

### "No route to host"

**Cause**: Network routing issue

**Solutions:**

1. **Check routing table**:
   ```bash
   ip route
   route -n
   ```

2. **Verify gateway**:
   ```bash
   ip route get 192.168.1.100
   ```

3. **Check for VPN/tunnel** interference

## Getting More Information

### Enable Debug Logging

Debug builds include logging:

```bash
# Build debug version
cargo build

# Set log level
RUST_LOG=debug ./target/debug/rperf3 --client 192.168.1.100
```

Available levels: `error`, `warn`, `info`, `debug`, `trace`

### Capture Network Traffic

Use tcpdump/wireshark for deep analysis:

```bash
# Capture rperf3 traffic
sudo tcpdump -i eth0 port 5199 -w rperf3.pcap

# Analyze with Wireshark
wireshark rperf3.pcap
```

### System Information

Collect diagnostic information:

```bash
# Network configuration
ip addr show
ip route show
ss -tunap

# System resources
free -h
df -h
uptime

# Interface details
ethtool eth0

# Kernel parameters
sysctl -a | grep -i tcp
```

## Reporting Issues

When reporting bugs, include:

1. **Version information**:
   ```bash
   rperf3 --version
   rustc --version
   uname -a
   ```

2. **Command used**:
   ```bash
   rperf3 --client 192.168.1.100 --time 10
   ```

3. **Expected vs actual behavior**

4. **Error messages** (full output)

5. **System information**:
   - OS and version
   - Network setup
   - Hardware specs

6. **Steps to reproduce**

## See Also

- [Performance Tips](Performance-Tips) - Optimization strategies
- [Understanding Output](Understanding-Output) - Interpreting results
- [FAQ](FAQ) - Frequently asked questions
- [Getting Started](Getting-Started) - Basic usage guide
