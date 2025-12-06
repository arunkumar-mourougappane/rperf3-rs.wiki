# Understanding Output

Learn how to interpret rperf3-rs test results and metrics.

## Output Formats

rperf3-rs supports two output formats:

1. **Human-Readable**: Default, iperf3-compatible formatted text
2. **JSON**: Machine-readable structured data (`--json` flag)

## TCP Output

### TCP Client Output

```
[ ID] Interval           Transfer        Bitrate            Retr  Cwnd
[  5] 0.00-1.00 sec       2.92 GBytes   25.09 Gbits/sec       0   1215 KBytes
[  5] 1.00-2.00 sec       2.85 GBytes   24.49 Gbits/sec       0   1215 KBytes
[  5] 2.00-3.00 sec       2.89 GBytes   24.82 Gbits/sec       0   1215 KBytes
...
[  5] 0.00-10.00 sec     28.92 GBytes   24.84 Gbits/sec       0   sender
```

### Column Meanings

| Column | Description |
|--------|-------------|
| **ID** | Stream identifier (default: 5, matching iperf3) |
| **Interval** | Time range for this measurement in seconds |
| **Transfer** | Amount of data transferred in this interval |
| **Bitrate** | Data transfer rate (bits per second) |
| **Retr** | Number of TCP retransmissions in this interval |
| **Cwnd** | TCP congestion window size in KBytes |

### Interval Lines

Each interval line shows statistics for that specific time period:

```
[  5] 0.00-1.00 sec       2.92 GBytes   25.09 Gbits/sec       0   1215 KBytes
```

- **0.00-1.00 sec**: First second of the test
- **2.92 GBytes**: 2.92 gigabytes transferred in that second
- **25.09 Gbits/sec**: Transfer rate of 25.09 gigabits per second
- **0**: No retransmissions occurred
- **1215 KBytes**: Congestion window is 1.215 megabytes

### Summary Line

The final line shows cumulative statistics:

```
[  5] 0.00-10.00 sec     28.92 GBytes   24.84 Gbits/sec       0   sender
```

- **0.00-10.00 sec**: Entire test duration
- **28.92 GBytes**: Total data transferred
- **24.84 Gbits/sec**: Average transfer rate
- **0**: Total retransmissions
- **sender**: Indicates this is the sending side's summary

### TCP Server Output

Server-side also shows interval reports when enabled:

```
[ ID] Interval           Transfer        Bitrate
[  5] 0.00-1.00 sec       2.91 GBytes   25.01 Gbits/sec
[  5] 1.00-2.00 sec       2.84 GBytes   24.41 Gbits/sec
...
[  5] 0.00-10.00 sec     28.89 GBytes   24.81 Gbits/sec  receiver
```

Note: Server output doesn't show Retr or Cwnd columns (sender-side metrics only).

## UDP Output

### UDP Client Output

```
[ ID] Interval           Transfer        Bitrate            Jitter   Lost/Total
[  5] 0.00-1.00 sec        11.9 MBytes    99.8 Mbits/sec    0.023 ms  0/8512 (0%)
[  5] 1.00-2.00 sec        11.9 MBytes    99.9 Mbits/sec    0.019 ms  0/8521 (0%)
[  5] 2.00-3.00 sec        11.9 MBytes    99.8 Mbits/sec    0.021 ms  0/8515 (0%)
...
[  5] 0.00-10.00 sec       119 MBytes    99.8 Mbits/sec    0.021 ms  0/85123 (0%)  sender
```

### UDP Column Meanings

| Column | Description |
|--------|-------------|
| **ID** | Stream identifier |
| **Interval** | Time range for this measurement |
| **Transfer** | Amount of data sent/received |
| **Bitrate** | Data transfer rate |
| **Jitter** | Packet delay variation (RFC 3550) |
| **Lost/Total** | Lost packets / Total packets (percentage) |

### UDP Metrics Explained

**Jitter**: Measures network stability

- Lower is better (< 1 ms is excellent)
- High jitter indicates variable latency
- Calculated per RFC 3550

**Packet Loss**: Reliability indicator

- `0/8512 (0%)`: 0 packets lost out of 8,512 total (0% loss)
- Any loss > 0% indicates network issues
- Acceptable thresholds vary by application

### UDP Summary

```
[  5] 0.00-10.00 sec       119 MBytes    99.8 Mbits/sec    0.021 ms  0/85123 (0%)  sender
```

- Shows cumulative statistics for entire test
- Compare bandwidth to requested (`--bandwidth`) to see if target was met

## Interpreting Results

### Good TCP Results

**Indicators of healthy TCP connection:**

```
[  5] 0.00-1.00 sec       2.92 GBytes   25.09 Gbits/sec       0   1215 KBytes
```

- High throughput relative to link capacity
- **Zero retransmissions** (`Retr` column shows 0)
- Stable congestion window size
- Consistent bitrate across intervals

### Problematic TCP Results

**Warning signs:**

```
[  5] 0.00-1.00 sec        125 MBytes    1.05 Gbits/sec      47    512 KBytes
[  5] 1.00-2.00 sec         98 MBytes     823 Mbits/sec      52    384 KBytes
```

- **High retransmissions**: Network congestion or packet loss
- **Varying throughput**: Unstable connection
- **Small congestion window**: TCP backing off due to congestion
- **Low throughput**: May indicate network limitations or issues

### Good UDP Results

**Healthy UDP transmission:**

```
[  5] 0.00-1.00 sec        11.9 MBytes    99.8 Mbits/sec    0.023 ms  0/8512 (0%)
```

- Actual bitrate matches target bandwidth (--bandwidth 100M)
- Zero packet loss (0%)
- Low, stable jitter (< 1 ms)

### Problematic UDP Results

**Warning signs:**

```
[  5] 0.00-1.00 sec        11.9 MBytes    99.8 Mbits/sec    5.234 ms  432/8512 (5.1%)
```

- **High packet loss** (5.1%): Network congestion or capacity exceeded
- **High jitter** (5.234 ms): Unstable network with variable latency
- **Bitrate much lower than target**: Network cannot sustain requested bandwidth

## Server vs Client Perspective

### Normal Mode

```
Client: sender   (client sends data to server)
Server: receiver (server receives data from client)
```

- Client output shows **sender** metrics
- Server output shows **receiver** metrics

### Reverse Mode (`--reverse`)

```
Client: receiver (client receives data from server)
Server: sender   (server sends data to client)
```

- Client output shows **receiver** metrics
- Server output shows **sender** metrics

## Interval vs Summary

### Interval Reports

- Show real-time statistics during the test
- Controlled by `--interval` flag (default: 1 second)
- Useful for observing patterns and variations
- Each interval is independent

### Summary Report

- Final line showing cumulative statistics
- Averages and totals for entire test duration
- Most important for overall performance assessment

## JSON Output Structure

With `--json` flag, output is structured data:

```json
{
  "start": {
    "connected": [...],
    "test_start": {...}
  },
  "intervals": [
    {
      "streams": [...],
      "sum": {...}
    }
  ],
  "end": {
    "sum_sent": {
      "bytes": 31041224704,
      "bits_per_second": 24832979763.2
    }
  }
}
```

Parse with tools like `jq`:

```bash
# Get final throughput
rperf3 --client 192.168.1.100 --json | jq '.end.sum_sent.bits_per_second'

# Get all interval bitrates
rperf3 --client 192.168.1.100 --json | jq '.intervals[].sum.bits_per_second'
```

## Units and Conversions

### Transfer Units

- **Bytes**: B, KBytes, MBytes, GBytes
- **1 KByte** = 1,024 Bytes
- **1 MByte** = 1,024 KBytes = 1,048,576 Bytes
- **1 GByte** = 1,024 MBytes = 1,073,741,824 Bytes

### Bitrate Units

- **Bits per second**: bps, Kbits/sec, Mbits/sec, Gbits/sec
- **1 Kbit/sec** = 1,000 bits/sec
- **1 Mbit/sec** = 1,000,000 bits/sec
- **1 Gbit/sec** = 1,000,000,000 bits/sec

### Quick Conversion

To convert bytes to bits: multiply by 8

```
2.92 GBytes = 2.92 × 8 = 23.36 Gbits
```

## Common Patterns

### Stable Network

```
[  5] 0.00-1.00 sec       2.92 GBytes   25.09 Gbits/sec       0   1215 KBytes
[  5] 1.00-2.00 sec       2.91 GBytes   25.01 Gbits/sec       0   1215 KBytes
[  5] 2.00-3.00 sec       2.92 GBytes   25.06 Gbits/sec       0   1215 KBytes
```

Consistent throughput, no retransmissions, stable congestion window.

### Congested Network

```
[  5] 0.00-1.00 sec       1.45 GBytes   12.46 Gbits/sec      15    892 KBytes
[  5] 1.00-2.00 sec       1.23 GBytes   10.57 Gbits/sec      23    512 KBytes
[  5] 2.00-3.00 sec       1.67 GBytes   14.35 Gbits/sec       8    768 KBytes
```

Variable throughput, retransmissions, fluctuating congestion window.

### Bandwidth-Limited

```
[  5] 0.00-1.00 sec        119 MBytes    1.00 Gbits/sec       0    512 KBytes
[  5] 1.00-2.00 sec        119 MBytes    1.00 Gbits/sec       0    512 KBytes
[  5] 2.00-3.00 sec        119 MBytes    1.00 Gbits/sec       0    512 KBytes
```

Consistent throughput at network limit, no retransmissions, stable window.

## See Also

- [Usage Examples](Usage-Examples) - Practical testing scenarios
- [Performance Tips](Performance-Tips) - Optimization strategies
- [Troubleshooting](Troubleshooting) - Diagnosing issues from output
