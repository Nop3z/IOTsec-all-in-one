---
title: "Concurrency in the Linux IP stack using RSS and IP fragmentation"
source: "Google Project Zero"
url: https://projectzero.google/2026/12/linux-ip-concurrency.html
published: 2026-12-18
fetched: 2026-12-21T14:33:45.540689+08:00
category: "协议安全"
score: 6.8
keywords: ["race condition", "kernel"]
sha256: 0fab778601a0b00ad6f1c8ecfd75317a3161a4fa4f67db4c4560ece8b1f6b17a
bytes: 14688
truncated: false
body_mode: fulltext
kind: theory
status: published
published_at: 2026-12-21T14:51:17.899059+08:00
---

# Concurrency in the Linux IP stack using RSS and IP fragmentation

> 来源：Google Project Zero · 2026-12-18 · [原文](https://projectzero.google/2026/12/linux-ip-concurrency.html)
> 自动抓取快照，仅供安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：Linux 内核 TCP 竞态 CVE-2026-98432 需要让**同一连接的报文被并发处理**；公开讨论多用 MPTCP，而 Project Zero 展示了另一条路：**RSS（多队列分核）+ IP 分片重组**让同一连接的包落在不同 CPU 上并发进入 TCP 栈。
- **价值**：对做网络设备/嵌入式 Linux（路由器、防火墙、IoT 网关）安全的人，这类“不必依赖 MPTCP 也能触发”的路径直接决定修复范围；作者刻意先讲清并发机制、再谈利用可行性。
- **难度**：极高 —— 需要 Linux 网络栈、RSS/分片重组与竞态理解。

The recent Linux kernel TCP race condition CVE-2026-98432 can be triggered through concurrent processing of incoming packets associated with a single TCP connection. The main publicly-discussed approach to trigger such concurrent processing is Multipath TCP. This post describes an alternate way to cause such concurrent processing through the interaction of Receive-Side Scaling and IP fragmentation.

My goal here is not to explore how feasible it is to exploit this bug in practice, since that likely depends on environmental factors and the process model used by the targeted userspace TCP server. Instead, I want to show the mechanism of how this type of concurrency can occur to encourage comprehensive remediation of the issue.

Thanks to Willem de Bruijn for discussing the idea and pointing me to relevant documentation. more

## Background: Receive-Side Scaling (RSS)

If you’re not familiar with Receive-Side Scaling (RSS), you may want to read the Linux kernel documentation or Microsoft documentation. Here is a summary:

For performance reasons, modern network interface controllers (NIC) distribute incoming packets across multiple hardware queues, each of which has its own interrupt number that the operating system can route to a specific CPU core. This allows the operating system to distribute incoming network traffic across multiple CPU cores, which each read packets from their assigned hardware queue. For efficiency, packets associated with a single logical connection should be routed to the same queue, so that they stay ordered and don’t cause lock contention or cache contention between CPU cores. This is normally done by having the network card hash source/destination information from the packet, and selecting a hardware queue based on the hash. Typically, the hashed information is the 4-tuple (meaning the source/destination IP addresses and TCP/UDP port numbers), though it can also just be the source/destination IP addresses.

There are other related software mechanisms such as RPS/RFS; in this post, I assume that those are disabled.

You can see this in action by running the following command on a machine with a network card that supports RSS:

```
bpftrace -e 'fentry:tcp_v4_rcv {$
skb
=
args.skb
;

$ip
=(
struct iphdr
*
)(
$skb
->head+
$skb
->network_header
)
;

$tcp
=(
struct tcphdr
*
)
$skb
->data
;

printf
(
"[cpu %d] %s:%u -> %s:%u
\n
"
, cpu, ntop
(
$ip
->saddr
)
, bswap
(
$tcp
->source
)
, ntop
(
$ip
->daddr
)
, bswap
(
$tcp
->dest
))
;
}
'

Attached 1 probe
```

Then, establish some TCP connections to the machine from another machine via IPv4, for example with nc, and send data over them. You should see output like this, showing that packets with the same 4-tuple arrive on the same hardware queue, while different 4-tuples are distributed across different hardware queues:

```
[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 0] 172.16.243.1:52688 ->

172.16.243.81:22

[cpu 1] 172.16.243.1:52672 ->

172.16.243.81:22
```

RSS by itself can already make some types of race conditions (involving mutable global state in kernel networking code) triggerable. For example, CVE-2019-8717 was a remotely reachable kernel race leading to double-free in macOS, which I only managed to trigger back then by attaching two network interfaces to the tested system. I think back then, I didn’t realize that RSS exists, so I didn’t test whether it could instead be triggered by sending packets to the target machine over the network from multiple source IP addresses.

## Sidenote: irqbalance

If you see traffic with one 4-tuple arrive on different CPU cores over time, that might be due to the irqbalance daemon reassigning the IRQ affinities of the hardware queues; you can see in /proc/interrupts which CPU cores interrupts from each hardware queue have been delivered to. The Broadcom BCM5762 NIC I’m testing with only has two hardware receive (rx) queues, and on my test system, its IRQ affinities stay fixed:

```
cat /proc/interrupts
            CPU0       CPU1       CPU2       CPU3
[...]
  51:          0          0          0      15603  IR-PCI-MSIX-0000:01:00.0    0-edge      eth0-tx-0
  52:      15655          0          0          0  IR-PCI-MSIX-0000:01:00.0    1-edge      eth0-rx-1
  53:          0         35          0          0  IR-PCI-MSIX-0000:01:00.0    2-edge      eth0-rx-2
[...]
```

## RSS and IP fragmentation

When an IP packet is fragmented, some of the fragments do not contain TCP/UDP headers, and so it is impossible for the NIC’s RSS logic to determine port numbers for such fragments.

Regarding such cases, Microsoft documentation says:

> If a NIC receives a packet that has both IP and TCP headers, NDIS_HASH_TCP_IPV4 should not always be used. In the case of a fragmented IP packet, NDIS_HASH_IPV4 must be used. This includes the first fragment which contains both IP and TCP headers.

In other words, IP-fragmented TCP packets are hashed in a different way than normal TCP packets (based only on IP addresses), and will therefore typically end up on a different hardware queue.

To demonstrate this, with the same bpftrace command as before running on the target system, this can be observed by sending packets to the target system with hping3. This utility can send TCP packets and force IP fragmentation with the flag -f. The following shows commands run on the sending system, plus indented lines showing resulting bpftrace output on the target system:

```
hping3 -c 10 -s 1 -p ++1 172.16.243.81

    [cpu 1] 172.16.243.1:1 ->

172.16.243.81:1

    [cpu 0] 172.16.243.1:2 ->

172.16.243.81:2

    [cpu 1] 172.16.243.1:3 ->

172.16.243.81:3

    [cpu 0] 172.16.243.1:4 ->

172.16.243.81:4

    [cpu 1] 172.16.243.1:5 ->

172.16.243.81:5

    [cpu 0] 172.16.243.1:6 ->

172.16.243.81:6

    [cpu 1] 172.16.243.1:7 ->

172.16.243.81:7

    [cpu 1] 172.16.243.1:8 ->

172.16.243.81:8

    [cpu 0] 172.16.243.1:9 ->

172.16.243.81:9

    [cpu 1] 172.16.243.1:10 ->

172.16.243.81:10

hping3 -c 10 -s 1 -p ++1 172.16.243.81 -f

    [cpu 0] 172.16.243.1:1 ->

172.16.243.81:1

    [cpu 0] 172.16.243.1:2 ->

172.16.243.81:2

    [cpu 0] 172.16.243.1:3 ->

172.16.243.81:3

    [cpu 0] 172.16.243.1:4 ->

172.16.243.81:4

    [cpu 0] 172.16.243.1:5 ->

172.16.243.81:5

    [cpu 0] 172.16.243.1:6 ->

172.16.243.81:6

    [cpu 0] 172.16.243.1:7 ->

172.16.243.81:7

    [cpu 0] 172.16.243.1:8 ->

172.16.243.81:8

    [cpu 0] 172.16.243.1:9 ->

172.16.243.81:9

    [cpu 0] 172.16.243.1:10 ->

172.16.243.81:10
```

As you can see, normal TCP SYN packets are distributed across different hardware queues, but fragmented packets (-f) all go to the same hardware queue independent of port numbers.

From a security perspective, this means that by sending a mix of normal TCP packets and IP-fragmented TCP packets to a target system with a network card that uses RSS, it is possible to cause two CPU cores to concurrently handle packets associated with a single TCP connection. This is relevant for security issues such as the recent CVE-2026-98432, which involves one CPU core processing a duplicate TCP SYN while another CPU core handles other packets of the same TCP connection.

## Testing it with mdelay() and KASAN

To test this on kernel 7.2.9 built with CONFIG_KASAN=y and CONFIG_PREEMPT=y (which makes it easier to create quiescent RCU states without blocking function calls), I patched a delay into ip_options_build to widen the race window:

```
diff --git a/net/ipv4/ip_options.c b/net/ipv4/ip_options.c
index 09d745112c15..79573012e105 100644
--- a/net/ipv4/ip_options.c
+++ b/net/ipv4/ip_options.c
@@ -29,6 +29,7 @@

 #
include <net/route.h>

 #
include <net/cipso_ipv4.h>

 #
include <net/ip_fib.h>

+#
include <linux/delay.h>

 /*
  * Write options to IP header, record destination address to
@@ -46,6 +47,10 @@ void ip_options_build(struct sk_buff *skb, struct ip_options *opt,
 {

 	unsigned char *iph = skb_network_header(skb);

+  pr_warn("%s: begin delay\n", __func__);

+  mdelay(200);

+  pr_warn("%s: end delay\n", __func__);

+

 	memcpy(&(IPCB(skb)->
opt
)
, opt, sizeof
(
struct ip_options
))
;

 	memcpy(iph + sizeof(struct iphdr), opt->
__data, opt->optlen
)
;

 	opt = &(IPCB(skb)->
opt
)
;
```

Then, from a separate client machine, I ran a testcase that does the following:

- Send a TCP SYN to port 22, on which sshd is listening.
- Receive a SYN+ACK.
- Send a duplicate TCP SYN [fragmented].
- Wait 20ms.
- Send an ACK in response to the received SYN+ACK.
- Wait 20ms.
- Send an RST to terminate the connection.

If the fragmented and non-fragmented packets arrive on different hardware queues, this causes the following KASAN splat. Note that the “Freed by” backtrace is from the sshd child process shutting down, showing that because of sshd’s forking process model, sshd had to accept the socket, spawn a child process, and then that child process had to exit again, all within the race window to cause the UAF in this test environment.

```
[  592.020871] BUG: KASAN: slab-use-after-free in ip_options_build+0x94/0x1da
[  592.020871] Read of size 16 at addr ffff8881043e6f10 by task swapper/0/0

[  592.020871] CPU: 0 UID: 0 PID: 0 Comm: swapper/0 Not tainted 7.2.9-dirty #
5 PREEMPT
(
full
)

[  592.020871] Hardware name: HP HP EliteDesk 705 G3 SFF/8265, BIOS P06 Ver. 02.04 03/05/2017
[  592.020871] Call Trace:

[  592.020871]  <IRQ>

[...]
[  592.020871]  kasan_report+0xdb/0x120
[...]
[  592.020871]  kasan_check_range+0x134/0x220
[  592.020871]  __asan_memcpy+0x23/0x60
[  592.020871]  ip_options_build+0x94/0x1da
[  592.020871]  ip_build_and_send_pkt+0x2d3/0x460
[  592.020871]  tcp_v4_send_synack+0x295/0x370
[...]
[  592.020871]  tcp_rtx_synack+0xc8/0x2a0
[...]
[  592.020871]  tcp_check_req+0x8cf/0xeb0
[...]
[  592.020871]  tcp_v4_rcv+0x996/0x1bb0
[...]
[  592.020871]  ip_protocol_deliver_rcu+0x34/0x190
[  592.020871]  ip_local_deliver_finish+0x133/0x200
[  592.020871]  ip_local_deliver+0x11c/0x220
[...]
[  592.020871]  ip_sublist_rcv+0x543/0x600
[...]
[  592.020871]  ip_list_rcv+0x22f/0x2f0
[...]
[  592.020871]  __netif_receive_skb_list_core+0x4fa/0x530
[...]
[  592.020871]  netif_receive_skb_list_internal+0x3fb/0x590
[...]
[  592.020871]  napi_complete_done+0x12b/0x420
[...]
[  592.020871]  tg3_poll_msix+0x170/0x2f0
[  592.020871]  __napi_poll+0x1ee/0x2a0
[  592.020871]  net_rx_action+0x278/0x530
[...]
[  592.020871]  handle_softirqs+0x11a/0x380
[  592.020871]  __irq_exit_rcu+0xe9/0x160
[  592.020871]  common_interrupt+0xa1/0xd0

[  592.020871]  </IRQ>

[  592.020871]  <TASK>

[  592.020871]  asm_common_interrupt+0x26/0x40
[...]

[  592.020871]  </TASK>

[  592.020871] Allocated by task 0:
[...]
[  592.020871]  __kmalloc_noprof+0x22b/0x5a0
[  592.020871]  tcp_v4_route_req+0x126/0x1a0
[  592.020871]  tcp_conn_request+0x7f7/0x14b0
[  592.020871]  tcp_rcv_state_process+0xea7/0x2850
[  592.020871]  tcp_v4_do_rcv+0x127/0x540
[  592.020871]  tcp_v4_rcv+0x1b4b/0x1bb0
[  592.020871]  ip_protocol_deliver_rcu+0x34/0x190
[  592.020871]  ip_local_deliver_finish+0x133/0x200
[  592.020871]  ip_local_deliver+0x11c/0x220
[  592.020871]  ip_sublist_rcv+0x543/0x600
[  592.020871]  ip_list_rcv+0x22f/0x2f0
[  592.020871]  __netif_receive_skb_list_core+0x4fa/0x530
[  592.020871]  netif_receive_skb_list_internal+0x3fb/0x590
[  592.020871]  napi_complete_done+0x12b/0x420
[  592.020871]  tg3_poll_msix+0x170/0x2f0
[  592.020871]  __napi_poll+0x1ee/0x2a0
[  592.020871]  net_rx_action+0x278/0x530
[  592.020871]  handle_softirqs+0x11a/0x380
[  592.020871]  __irq_exit_rcu+0xe9/0x160
[  592.020871]  common_interrupt+0xa1/0xd0
[  592.020871]  asm_common_interrupt+0x26/0x40

[  592.020871] Freed by task 1365:
[...]
[  592.020871]  kfree+0x1bd/0x510
[  592.020871]  inet_sock_destruct+0x277/0x2f0
[  592.020871]  __sk_destruct+0x32c/0x360
[  592.020871]  inet_release+0x8d/0xf0
[  592.020871]  __sock_release+0x6c/0x140
[  592.020871]  sock_close+0x15/0x20
[  592.020871]  __fput+0x1ed/0x4c0
[  592.020871]  task_work_run+0xfa/0x170
[  592.020871]  do_exit+0x4ea/0x1270
[  592.020871]  do_group_exit+0x58/0xe0
[  592.020871]  __x64_sys_exit_group+0x2a/0x30
[  592.020871]  x64_sys_call+0x102c/0x1530
[  592.020871]  do_syscall_64+0x57/0x530
[  592.020871]  entry_SYSCALL_64_after_hwframe+0x76/0x7e
[...]
```

## Conclusion

The interaction between RSS and IPv4 fragmentation can be used to cause concurrent processing of incoming packets related to a single TCP flow; this can be relevant for triggering concurrency bugs in the network stack and should be taken into account when assessing severity and impact of such issues.

Concurrency in the network stack can also be relevant for timing attacks; I will cover this topic in a later post.
