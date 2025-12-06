# Performance Tips

Optimize your network performance testing with rperf3-rs.

## Hardware Considerations

### CPU

Network testing at high speeds requires significant CPU resources:

- **10 Gbps+**: Multi-core CPU recommended
- **25 Gbps+**: High-performance CPU essential
- **40+ Gbps**: Consider CPU affinity and NUMA awareness

**Monitor CPU usage during tests:**

```bash
# Run test while watching CPU
top &
rperf3 --client 192.168.1.100
```

If CPU is at 100%, you're CPU-bound, not network-bound.

### Network Interface

**Check your NIC capabilities:**

```bash
ethtool eth0 | grep Speed
```

Ensure interface supports your target throughput:

- 1 Gigabit Ethernet: ~940 Mbps realistic maximum
- 10 Gigabit Ethernet: ~9.4 Gbps realistic maximum
- 25 Gigabit Ethernet: ~23-24 Gbps realistic maximum

### Memory

High-throughput testing uses memory buffers:

- Ensure adequate free memory
- Watch for swapping during tests
- Consider increasing socket buffer sizes for high-latency links

## System Tuning

### TCP Buffer Sizes

For high-bandwidth, high-latency links, increase TCP buffers:

```bash
# Check current values
sysctl net.ipv4.tcp_rmem
sysctl net.ipv4.tcp_wmem

# Increase for high-bandwidth testing
sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 16777216"
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 16777216"
sudo sysctl -w net.core.rmem_max=16777216
sudo sysctl -w net.core.wmem_max=16777216
```

Make permanent by adding to `/etc/sysctl.conf`:

```
net.ipv4.tcp_rmem=4096 87380 16777216
net.ipv4.tcp_wmem=4096 65536 16777216
net.core.rmem_max=16777216
net.core.wmem_max=16777216
```

### TCP Congestion Control

Different algorithms for different scenarios:

```bash
# View available algorithms
sysctl net.ipv4.tcp_available_congestion_control

# Switch to BBR (recommended for high-speed links)
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr

# Or CUBIC (default, good for most cases)
sudo sysctl -w net.ipv4.tcp_congestion_control=cubic
```

**BBR**: Best for high-bandwidth, high-latency networks
**CUBIC**: Good general-purpose algorithm

### Interrupt Handling

For maximum performance, distribute network interrupts:

```bash
# Check current IRQ affinity
cat /proc/irq/*/smp_affinity_list | sort -u

# Enable Receive Packet Steering (RPS)
echo f > /sys/class/net/eth0/queues/rx-0/rps_cpus
```

### Disable Offloading (Debugging Only)

If experiencing issues, temporarily disable offloading:

```bash
# Disable TCP segmentation offload
sudo ethtool -K eth0 tso off gso off

# Re-enable after testing
sudo ethtool -K eth0 tso on gso on
```

**Note**: Only disable for debugging; offloading improves performance.

## Testing Best Practices

### Warm-Up Period

First test may show lower performance due to:

- ARP resolution
- Route cache population
- TCP slow start

**Solution**: Discard first test or use longer duration:

```bash
# Quick warm-up
rperf3 --client 192.168.1.100 --time 5

# Real test
rperf3 --client 192.168.1.100 --time 30
```

### Test Duration

**Recommended durations:**

- **Quick check**: 5-10 seconds
- **Standard test**: 30 seconds
- **Stability test**: 60-300 seconds
- **Long-term monitoring**: 600+ seconds

Longer tests provide more accurate averages and reveal patterns.

### Interval Selection

Choose interval based on test duration:

- **Short tests (< 10s)**: 0.5-1 second intervals
- **Medium tests (10-60s)**: 1-2 second intervals
- **Long tests (> 60s)**: 5-10 second intervals

```bash
# Fine-grained monitoring
rperf3 --client 192.168.1.100 --time 10 --interval 0.5

# Long-term trend
rperf3 --client 192.168.1.100 --time 300 --interval 10
```

### Parallel Streams

Use parallel streams to:

- Maximize throughput on high-bandwidth links
- Test aggregate capacity
- Overcome single-stream limitations

**Guidelines:**

```bash
# Single stream (baseline)
rperf3 --client 192.168.1.100

# 4 streams (good for 10 Gbps+)
rperf3 --client 192.168.1.100 --parallel 4

# 8 streams (good for 40 Gbps+)
rperf3 --client 192.168.1.100 --parallel 8
```

**Note**: More streams = more CPU overhead. Balance based on needs.

## UDP Testing Optimization

### Bandwidth Setting

Set realistic bandwidth limits:

```bash
# Start conservative
rperf3 --client 192.168.1.100 --udp --bandwidth 100M

# Gradually increase
rperf3 --client 192.168.1.100 --udp --bandwidth 500M
rperf3 --client 192.168.1.100 --udp --bandwidth 1G
```

### Packet Loss Analysis

If seeing packet loss:

1. **Reduce bandwidth**:
   ```bash
   rperf3 --client 192.168.1.100 --udp --bandwidth 50M
   ```

2. **Check buffer sizes**:
   ```bash
   sysctl net.core.rmem_default
   sysctl net.core.wmem_default
   ```

3. **Monitor drops**:
   ```bash
   netstat -su | grep -i drop
   ```

### Jitter Optimization

High jitter indicates:

- Network congestion
- Competing traffic
- Hardware issues

**Reduce jitter:**

- Test during off-peak hours
- Use dedicated network path
- Check for faulty hardware
- Enable QoS/traffic shaping

## Firewall and Security

### Minimize Overhead

Disable firewall during testing for baseline:

```bash
# Debian/Ubuntu
sudo ufw disable

# RHEL/CentOS
sudo systemctl stop firewalld

# Re-enable after testing
sudo ufw enable  # or sudo systemctl start firewalld
```

### Allow Specific Traffic

If firewall must stay enabled:

```bash
# Allow rperf3 default port
sudo ufw allow 5199/tcp
sudo ufw allow 5199/udp
```

## Environmental Factors

### Reduce Background Traffic

For accurate measurements:

```bash
# Stop unnecessary services
sudo systemctl stop <service>

# Check current connections
ss -tunap

# Monitor bandwidth usage
iftop -i eth0
```

### Test Timing

Consider:

- **Time of day**: Off-peak hours for baseline
- **Day of week**: Weekends often have lower traffic
- **Network events**: Avoid during backups, updates

### Temperature

High CPU load can cause thermal throttling:

- Monitor CPU temperature during tests
- Ensure adequate cooling
- Consider CPU frequency scaling settings

## Achieving Maximum Throughput

### Local Testing (Localhost)

Expected performance on modern hardware:

```bash
rperf3 --client 127.0.0.1
```

**Typical results:** 25-30 Gbps

If lower:
- Check CPU frequency scaling
- Verify no background processes
- Try release build: `cargo build --release`

### LAN Testing (1 Gbps)

Expected: ~940 Mbps (theoretical maximum with Ethernet overhead)

If lower:
- Check for 100 Mbps auto-negotiation issue
- Verify full-duplex mode
- Test with parallel streams

```bash
# Verify link speed
ethtool eth0 | grep "Speed\|Duplex"
```

### LAN Testing (10 Gbps+)

Expected: ~9.4 Gbps (1 stream), higher with parallel streams

If lower:
- Use parallel streams: `--parallel 4`
- Tune TCP buffers (see above)
- Check CPU usage
- Verify MTU size: `ip link show`

### WAN Testing

Factors affecting WAN performance:

- **Latency**: Higher latency requires larger TCP buffers
- **Packet loss**: Even 0.1% loss significantly impacts TCP
- **Routing**: Multiple hops add overhead

**Optimize for WAN:**

```bash
# Calculate bandwidth-delay product
# BDP = Bandwidth × RTT
# Buffer size should be 2× BDP

# For 100 Mbps link with 50ms RTT:
# BDP = 100,000,000 × 0.05 = 5,000,000 bits = 625,000 bytes
# Buffer = 1,250,000 bytes (2× BDP)
```

## Benchmarking Methodology

### Establishing Baseline

1. **Test localhost** (no network hardware):
   ```bash
   rperf3 --client 127.0.0.1
   ```

2. **Test local machine** (through NIC):
   ```bash
   rperf3 --client $(hostname -I | awk '{print $1}')
   ```

3. **Test LAN** (through switch):
   ```bash
   rperf3 --client 192.168.1.100
   ```

4. **Compare results** to isolate bottlenecks

### Repeatability

Run multiple tests and average:

```bash
#!/bin/bash
for i in {1..5}; do
    echo "Run $i:"
    rperf3 --client 192.168.1.100 --time 30 --json >> results.json
    sleep 10
done

# Average results
jq '.end.sum_sent.bits_per_second' results.json | \
    awk '{sum+=$1; count++} END {print sum/count}'
```

### Documentation

Record test conditions:

- Date and time
- Hardware specifications
- OS and kernel version
- Network topology
- System tuning applied
- Background load

## Troubleshooting Performance

### Low Throughput Checklist

1. **Verify link speed**: `ethtool eth0`
2. **Check CPU usage**: `top`
3. **Monitor retransmissions**: Look for `Retr` column
4. **Test with parallel streams**: `--parallel 4`
5. **Increase TCP buffers**: See system tuning above
6. **Try different congestion control**: BBR vs CUBIC
7. **Check for packet loss**: Use UDP mode
8. **Verify MTU size**: `ip link show`

### High Retransmissions

If seeing many retransmissions:

- Network congestion or packet loss
- Faulty cable or hardware
- Misconfigured switch/router
- Buffer overflow

**Diagnose:**

```bash
# Check interface errors
ip -s link show eth0

# Monitor TCP statistics
ss -ti
```

### Variable Performance

If throughput fluctuates:

- Competing traffic
- CPU thermal throttling
- Network congestion
- Interrupt handling issues

**Stabilize:**

- Test during quiet period
- Monitor system temperature
- Distribute interrupts across CPUs
- Increase test duration for better average

## See Also

- [Understanding Output](Understanding-Output) - Interpreting metrics
- [Troubleshooting](Troubleshooting) - Solving common issues
- [Usage Examples](Usage-Examples) - Practical scenarios
