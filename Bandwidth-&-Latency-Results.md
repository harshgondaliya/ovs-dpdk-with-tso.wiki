# Bandwidth & Latency Results

Qperf tool was used to measure the bandwidth and latency for Inter-VM communication through OvS and OvS-DPDK bridge. Bandwidth & Latency measurements were done for both TCP and UDP Connections.

As compared with OvS bridge, the following performance enhancements were seen while using OvS-DPDK bridge:  

**Bandwidth for TCP connection (tcp_bw)** - 93.16% increase  
**Bandwidth for UDP connection (udp_bw)** - 78.57% increase  
**Latency for TCP connection (tcp_lat)** - 43.28% decrease  
**Latency for UDP connection (udp_lat)** - 55.84% decrease  

## Readings
All readings mentioned below are average readings reported by qperf after running the test for 60s duration.
<img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/results/results_table.PNG">

## Screenshots

**Bandwidth & Latency for TCP Connection using OvS**    
<img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/results/ovs_tcp.png" width="619" 
height="211">

**Bandwidth & Latency for TCP Connection using OvS-DPDK**  
<img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/results/ovs-dpdk_tcp.png" width="619" height="211">

**Bandwidth & Latency for UDP Connection using OvS**  
<img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/results/ovs_udp.png" width="619" height="211">

**Bandwidth & Latency for UDP Connection using OvS-DPDK**  
<img src="https://github.com/harshgondaliya/ovs-dpdk-with-tso/blob/master/results/ovs-dpdk_udp.png" width="619" height="211">