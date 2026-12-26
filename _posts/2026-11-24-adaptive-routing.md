---
title: "Modern RDMA: Adaptive Routing"
topic: Operating System and Kernel Bypassing
summary_by: Gemini
description: >-
  How Adaptive Routing works in modern RoCEv2 data center networks. Starting from hop-by-hop L2
  switching, L3 MAC rewriting, and a three-tier Clos fabric, it explains ECMP's 5-tuple hash and
  why ECMP and flowlet-based variations fall short for paced, order-sensitive RDMA traffic. It then
  contrasts packet spraying with Adaptive Routing—highlighting the switch and NIC support required
  via IRN's per-QP bitmap, out-of-order DMA, and BDP-FC cap—and surveys real papers and products
  across commodity switches with smart NICs (AWS SRD, Ultra Ethernet, MRC, PLB, Meta Enhanced
  ECMP), full-stack solutions (InfiniBand, Spectrum-X), and in-network reordering (ConWeave).
---

# Modern RDMA: Adaptive Routing

Modern data center fabrics offer many parallel paths between any two servers, yet standard Ethernet forwarding often leaves a third of that capacity idle under AI training and RDMA workloads. This post traces the path from basic hop-by-hop routing and ECMP to why ECMP and flowlets break down for RoCEv2, how packet spraying and Adaptive Routing work, and how real papers and products—especially commodity-switch, smart-NIC designs—put them into practice.

## Contents
{: .no_toc}

* TOC
{:toc}

## 1. How Ethernet forwarding and routing work

Tracing a single packet from sender to receiver shows where load balancing fits:

1. **Inside the LAN (L2 switching).** When a host sends a packet to another subnet, it wraps the IP packet in an Ethernet frame with its own NIC as the **source MAC** and its default gateway (local router) as the **destination MAC**. An L2 switch looks up the destination MAC and forwards the frame out the right port without altering MAC or IP addresses.
2. **At each router (L3 routing).** The router strips the L2 header, looks up the **destination IP** in its forwarding table, and decrements TTL. It then wraps the IP packet in a *new* Ethernet frame: **source MAC** becomes its own outgoing interface, and **destination MAC** becomes the next-hop router's MAC. Source and destination **IP addresses stay unchanged** end to end.
3. **Final delivery.** This MAC-rewriting hop repeats until a router attached to the destination's LAN sets the destination MAC to the target host's NIC and hands it off through the local switch.

In a data center Clos (leaf-spine) fabric, ToR, leaf, and spine switches act as L3 routers. Between any two racks lie many shortest, equal-cost paths—through different leaf and spine switches—so each router faces a choice of next hop rather than a single fixed one.

![A three-tier Clos network: Spine switches on top, Leaf switches in the middle, and ToR switches at the bottom grouped into podsets, with servers under each ToR.](/assets/images/posts/rdma-over-commodity-ethernet/clos.svg)
*A three-tier Clos fabric from my [Microsoft RoCE notes](/blogs/rdma-over-commodity-ethernet.html#14-the-network-a-three-tier-clos): multiple equal-cost paths link any two podsets.*

## 2. What ECMP is

**Equal-Cost Multi-Path (ECMP)** is the standard rule routers use to choose among equal-cost next hops. Each router hashes the packet's **5-tuple**:

1. **Source IP**
2. **Destination IP**
3. **IP protocol** (e.g., TCP = 6, UDP = 17)
4. **Source port**
5. **Destination port**

It computes `hash(5-tuple) mod N` (for *N* equal-cost next hops) and forwards the packet out the chosen port. Every router along the path runs this statelessly at line rate with no coordination.

- **Strength:** Every packet of a flow shares the same 5-tuple, so it follows one path and arrives **in order**.
- **In RoCEv2:** RoCEv2 runs over UDP with a fixed destination port (`4791`) and a source port fixed per Queue Pair (QP) ([RoCEv2 post](/blogs/os/rocev2.html#rocev2-packet), [Microsoft notes, section 1.3](/blogs/rdma-over-commodity-ethernet.html#13-infiniband-iwarp-and-rocev2)). Under ECMP, **one QP is one flow pinned to one path**.
- **Blind spot:** ECMP ignores how big each flow is and how congested each link is.

## 3. Why ECMP and its variations fail for RoCEv2

### 3.1 Hash collisions on large flows

With many small flows, hashing averages out. AI training and RDMA workloads do the opposite: a few long-lived, line-rate flows per GPU with low 5-tuple entropy. Under uniform hashing (balls into bins), *n* line-rate flows on *n* uplinks collide almost surely—for *n* = 8, the chance of zero collisions is just 0.24%, and only **65.6%** of uplinks carry traffic on average (falling to 1 − 1/*e* ≈ 63.2% as *n* grows).

![Leaf L0 has four uplinks to spines S0 to S3 and on to leaf L1. Four senders under L0, A to D, each send a line-rate flow. ECMP hashes A to S0, B and C both to S2, and D to S3, so S1 is idle and B and C get half a link each: 3 of 4 uplinks busy, 75% of the bisection. A collective waits for its slowest flow, so with equal shares of data this step takes twice as long as on an even split. A table, my calculation for n flows hashed uniformly onto n uplinks: with n = 2, no collision 50% of the time and 75% of uplinks used on average; n = 4, 9.4% and 68.4%; n = 8, 0.24% and 65.6%; n = 16, 0.0001% and 64.4%; as n grows, 0 and 63.2%, that is 1 minus 1/e. P(no collision) is n! over n to the n; the expected share used is 1 minus (1 minus 1/n) to the n](/assets/images/posts/adaptive-routing/ecmp-collision.svg)

Collectives like AllReduce wait for the slowest flow, so two flows sharing a link run at half speed and double the step time. In practice, Microsoft's RoCE network topped out at **60% of bisection bandwidth** in a two-podset test due to ECMP collisions ([section 5.2 of those notes](/blogs/rdma-over-commodity-ethernet.html#52-throughput-across-two-podsets)).

### 3.2 Asymmetry after failures

When one link in a bundle fails, equal-cost paths no longer have equal capacity—yet ECMP still splits traffic evenly. Balancing strictly on a switch's *own* local port load can even do worse than ECMP: when downstream congestion slows flows on the degraded path, the upstream switch mistakes the lower rate for spare capacity and pushes *more* traffic into the bottleneck.

![Three copies of the same network: L0 connects to spines S0 and S1, which both connect to L1. Every link is 80 Gb/s (2 × 40) except S1 to L1, which is down to 40. L0 has 100 Gb/s of TCP traffic for L1. Static ECMP splits it 50/50; the lower half is capped at 40 by S1 to L1, for 90 Gb/s. Local congestion-aware balancing gets 80 Gb/s: TCP slows the lower flows, so L0 to S1 looks underused, and L0 moves more flows there until the upper path also carries only 40, worse than ECMP. Global congestion-aware balancing (CONGA) gets 100 Gb/s: L1's feedback says the lower path is full downstream, so L0 sends 60 via S0 and 40 via S1](/assets/images/posts/adaptive-routing/asymmetry.svg)

### 3.3 Why flowlets and static ECMP tweaks fall short

- **Flowlet switching (CONGA, LetFlow, Flare).** A **flowlet** is a burst of packets within a single flow, separated from the next burst by a quiet pause (idle gap). When that pause exceeds the delay difference between two paths, the switch can send the next burst down a different path without overtaking the previous one—keeping packets in order.
  - *Why TCP has flowlets:* TCP tends to send in **clumps**—bursts followed by short pauses from segmentation offload, slow start, and batched ACKs.
  - *Why RoCEv2 does not:* Rather than dumping clumps and going quiet, an RDMA NIC **paces** each QP in hardware: a timer spaces packets out evenly at the QP's allowed rate, like a metronome. That steady stream leaves almost no quiet pauses to mark a new flowlet (even at a 10 µs threshold, ConWeave measured RDMA flowlets as far larger than TCP's).
  - *And the penalty for guessing wrong:* Legacy RoCE NICs treat any out-of-order arrival as a loss, triggering go-back-N (ConnectX-5) or selective-repeat (ConnectX-6) retransmissions and rate cuts. On ConWeave's testbed, CONGA, LetFlow, and DRILL (per-packet local-queue selection) matched or lost to ECMP on RDMA.
- **Weighted ECMP (WCMP)** assigns static weights from topology; it helps fixed failures but cannot react to changing traffic.
- **Enhanced ECMP** adds extra header fields (such as destination QP) to the hash and uses more QPs per collective, improving collision odds without breaking the one-path-per-QP constraint.

## 4. Packet spraying and Adaptive Routing

### 4.1 Packet spraying vs. Adaptive Routing

- **Packet spraying** scatters each individual packet across all equal-cost paths—round-robin, randomly, or by changing a header entropy value per packet—instead of pinning a whole flow to one path. Long-lived collisions vanish immediately, at the cost of **packets arriving out of order**.
- **Adaptive Routing (AR)** applies the same per-packet steering **with load awareness**. Rather than picking blindly, the switch or host steers packets toward less-congested paths using real-time signals: local egress queue depth, neighbor status notifications, or end-to-end feedback (ECN marks, delay, echoed acknowledgments).

![Six numbered packets from one flow across three equal-cost paths (P1, P2, P3). Per flow (ECMP, WCMP): all six packets take P1; always in order (1 2 3 4 5 6), while P2 and P3 stay idle. Per flowlet (CONGA, LetFlow): packets 1 to 3 take P1, then a pause, then packets 4 to 6 take P2; stays in order if the pause is long enough, which works for bursty TCP but not paced RDMA. Per packet (Spraying / AR): packets spread across P1 (1, 4), P2 (2, 5), and P3 (3, 6); all paths stay busy, and packets may arrive out of order (e.g., 1 3 2 4 6 5).](/assets/images/posts/adaptive-routing/granularity.svg)

### 4.2 How it relates to RoCEv2

Classic RoCEv2 assumed a **lossless, in-order** network where any sequence gap meant a dropped packet. Per-packet spraying and AR deliberately break that assumption, so **effective Adaptive Routing requires support from both the switch and the NIC**:

- The **switch** either picks a less-congested path per packet or exposes multipath through standard ECMP hashing plus congestion signals (such as ECN marking or optional packet trimming).
- The **NIC** absorbs out-of-order packets and avoids treating normal reordering as packet loss.

The hardware blueprint comes straight from **IRN** ([IRN notes](/blogs/revisiting-network-support-for-rdma.html)), which solved out-of-order delivery for lossy RoCE:

- **Per-QP tracking window in hardware:** Each RC QP maintains a small, fixed-size **bitmap** tracking its cumulative ACK plus which higher packet sequence numbers (PSNs) have arrived via **NACKs** carrying one-packet **SACKs**. On loss recovery, the sender resends only missing packets instead of going back *N*.
- **Direct out-of-order DMA:** Rather than dropping out-of-order packets or buffering full payloads on the NIC, the receiver **DMAs each packet straight into its final host-memory address** as soon as it arrives and marks its bit in the bitmap ([section 4.3 of those notes](/blogs/revisiting-network-support-for-rdma.html#43-accepting-packets-out-of-order)).
- **BDP-FC (bandwidth-delay product cap):** The sender computes one static **bandwidth × delay** product (link rate × longest-path RTT—for example, ~110 1 KB packets at 40 Gb/s and a 24 µs RTT) and caps unacknowledged packets per QP to that window. Because the window only slides on cumulative ACKs, a QP in recovery stops piling new packets onto congestion—and the per-QP bitmap stays bounded and tiny (128 bits at 40 Gb/s). *(Dividing a shared link fairly across multiple QPs still falls to congestion control such as DCQCN, TIMELY, or NSCC.)*

Because spraying turns reordering into the common case, modern AR transports pair IRN-style out-of-order placement with smarter loss detection—such as checking per-path order via echoed entropy values, optional packet trimming, out-of-order arrival thresholds, and conservative timeouts ([section 2.1 of those notes](/blogs/revisiting-network-support-for-rdma.html#21-selective-retransmission)).

## 5. Papers, products, and real-world instances

Existing AR and multipath designs fall into three categories depending on what you own and can modify:

### 5.1 Commodity switches + smart NICs

The most active direction outside single-vendor fabrics keeps Ethernet switches simple—standard **ECMP hashing plus ECN marking**, with packet trimming optional—and pushes multipath intelligence to the NICs. Hosts cannot name a specific switch port directly, so they steer *indirectly* by changing an **entropy value (EV)** carried in the UDP source port or IPv6 flow label:

- **AWS SRD (2020, Nitro NICs).** One of the earliest large-scale deployments of packet spraying in production. SRD is reliable but *unordered*: each connection spreads packets across up to 64 paths at a time (a limit set by NIC memory, not the fabric) and steers around overloaded or failed links in hardware. Layers above either tolerate out-of-order completion directly (such as NVMe storage) or restore order in software.
- **Ultra Ethernet (UEC 1.0, 2025).** Standardizes host-driven spraying for open Ethernet AI fabrics. In **Reliable Unordered Delivery (RUD)**, the sender places an EV in the UDP source port and may change it on every packet, while switches run plain ECMP and ECN marking (trimming optional); congestion control (**NSCC**) operates per connection on ECN and delay. The design overview outlines three ways to pick EVs:
  - *Oblivious spraying:* pick a new EV every packet (recommended when switches support trimming).
  - *Path-aware spraying:* track and avoid EVs that came back ECN-marked or trimmed.
  - *REPS (Recycled Entropy Packet Spraying):* reuse EVs echoed back on ACKs. Because faster, less-congested paths return ACKs sooner, REPS naturally shifts traffic toward them—the same self-clocking feedback idea as LetFlow, moved down from flowlets to single packets.
- **MRC (Multipath Reliable Connection, 2026).** Backed by AMD, Broadcom, Intel, Microsoft, NVIDIA, and OpenAI (as an OCP specification), MRC brings UEC-style host-driven spraying directly to RoCE as a minimal extension of RC. The requester changes the EV per packet; the responder writes data out of order and **echoes each packet's EV inside selective ACKs**. That lets the sender map ECN marks and packet drops back to individual paths and abandon failed ones within a single round trip instead of waiting for routing-plane convergence. Its data path focuses on Writes and Write-with-immediate, with optional trimming.
- **Lighter-weight stepping stones (Google PLB & Meta Enhanced ECMP).** Both keep commodity switches and avoid full per-packet spraying:
  - *Google PLB (SIGCOMM'22):* keeps one path per flow, but when a connection sees high ECN marking for several RTTs in a row, the host picks a new random IPv6 flow label—preferring idle moments to avoid reordering. Deployed for TCP and Pony Express, it cut busy-switch utilization imbalance by 60% and packet drops by 33% (and its TCP version ships in Linux).
  - *Meta AI fabric (SIGCOMM'24):* stays strictly on ECMP but hashes the destination QP number too (**Enhanced ECMP**) and spreads each collective across more QPs, speeding up AllReduce by up to 40% (centralized traffic engineering added another 5–10%).

### 5.2 Full-stack (switch + NIC) solutions

When one vendor builds both ends, switches can steer every packet directly using live queue depth because the receiving NIC is guaranteed to handle reordering:

- **InfiniBand AR:** The Subnet Manager gives each destination a group of allowed output ports, and switches pick among them per packet by load. As IRN noted in 2018, ConnectX-5 already accepted out-of-order Writes and Reads for this.
- **NVIDIA Spectrum-X (2023):** Brings the same model to RoCE over Ethernet. Spectrum-4 (and newer) switches choose the least-loaded egress port per packet using local queues plus neighbor status notifications, while BlueField-3 and ConnectX-8 SuperNICs absorb reordering transparently. NVIDIA claims up to 95% effective bandwidth (and 1.6× off-the-shelf Ethernet AI network performance; vendor figures without a detailed public baseline).

### 5.3 No NIC modifications

- **ConWeave (SIGCOMM'23):** Built on Intel Tofino2 programmable switches so existing RoCE NICs require zero changes. The source ToR measures path delay roughly once per RTT and moves a flow only after prior out-of-order packets finish; the destination ToR holds packets from the new path in a paused queue until the old path's `TAIL` packet clears. That buys large FCT gains (42.3% lower average and 66.8% lower p99 FCT with IRN; 17.6% / 35.8% with lossless RDMA), but costs substantial switch resources (22% SRAM, 44% stateful ALUs, and 31 of 32 queues per 100 Gb/s port) and restricts each flow to at most two active paths at once.

## References

1. Mohammad Alizadeh et al. [CONGA: Distributed Congestion-Aware Load Balancing for Datacenters](https://dl.acm.org/doi/10.1145/2619239.2626316). SIGCOMM 2014.
2. Erico Vanini, Rong Pan, Mohammad Alizadeh, Parvin Taheri and Tom Edsall. [Let It Flow: Resilient Asymmetric Load Balancing with Flowlet Switching](https://www.usenix.org/conference/nsdi17/technical-sessions/presentation/vanini). NSDI 2017.
3. Cha Hwan Song, Xin Zhe Khooi, Raj Joshi, Inho Choi, Jialin Li and Mun Choon Chan. [Network Load Balancing with In-network Reordering Support for RDMA](https://dl.acm.org/doi/10.1145/3603269.3604849) (ConWeave). SIGCOMM 2023.
4. Soudeh Ghorbani, Zibin Yang, P. Brighten Godfrey, Yashar Ganjali and Amin Firoozshahian. [DRILL: Micro Load Balancing for Low-latency Data Center Networks](https://dl.acm.org/doi/10.1145/3098822.3098839). SIGCOMM 2017.
5. Srikanth Kandula, Dina Katabi, Shantanu Sinha and Arthur Berger. Dynamic Load Balancing Without Packet Reordering (Flare). ACM SIGCOMM CCR 37(2), 2007.
6. Mubashir Adnan Qureshi et al. [PLB: Congestion Signals are Simple and Effective for Network Load Balancing](https://research.google/pubs/plb-congestion-signals-are-simple-and-effective-for-network-load-balancing/). SIGCOMM 2022.
7. Leah Shalev et al. [A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC](https://ieeexplore.ieee.org/document/9167399) (SRD). IEEE Micro, 2020.
8. [SRD documentation](https://github.com/amzn/amzn-drivers/blob/master/kernel/linux/efa/SRD.txt). Amazon EFA driver.
9. [Turbocharging AI Workloads with NVIDIA Spectrum-X Networking Platform](https://developer.nvidia.com/blog/turbocharging-ai-workloads-with-nvidia-spectrum-x-networking-platform/). NVIDIA Technical Blog, 2023.
10. [Ultra Ethernet's Design Principles and Architectural Innovations](https://arxiv.org/abs/2508.08906). arXiv:2508.08906, 2025.
11. [The Multipath Reliable Connection (MRC) Transport](https://arxiv.org/abs/2606.18170). arXiv:2606.18170, 2026.
12. Adithya Gangidi et al. [RDMA over Ethernet for Distributed AI Training at Meta Scale](https://dl.acm.org/doi/10.1145/3651890.3672233). SIGCOMM 2024.
13. Chuanxiong Guo et al. [RDMA over Commodity Ethernet at Scale](https://dl.acm.org/doi/10.1145/2934872.2934908). SIGCOMM 2016.
14. Radhika Mittal et al. [Revisiting Network Support for RDMA](https://dl.acm.org/doi/10.1145/3230543.3230557). SIGCOMM 2018.
