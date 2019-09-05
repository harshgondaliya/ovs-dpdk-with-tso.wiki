# Bandwidth & Latency Results

Qperf tool was used to measure the bandwidth and latency for Inter-VM communication through OvS and OvS-DPDK bridge. Bandwidth & Latency measurements were done for both TCP and UDP Connections.

As compared with OvS bridge, the following performance enhancements were seen while using OvS-DPDK bridge:  


**Bandwidth for TCP connection (tcp_bw)** - 93.16% increase  
**Latency for TCP connection (tcp_lat)** - 43.28% decrease  
**Bandwidth for UDP connection (udp_bw)** - 78.57% increase  
**Latency for UDP connection (udp_lat)** - 55.84% decrease  

## Readings
All readings mentioned below are average readings reported by qperf after running the test for 60s duration.


