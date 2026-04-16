# SDN-Based Access Control System

**Course:** UE24CS252B — Computer Networks
**Project:** 11 — SDN-Based Access Control System
**Controller:** POX | **OpenFlow:** 1.0 | **Emulator:** Mininet

---

## Problem Statement

In traditional networks, access control relies on hardware firewalls or ACLs configured statically on each device. Software-Defined Networking (SDN) centralises this policy in a programmable controller, making it possible to enforce dynamic, host-level access control across the entire network from one place.

**Goal:** Allow only whitelisted (authorised) hosts to communicate. Any packet originating from an unauthorised host is silently dropped and a proactive drop rule is installed in the switch flow table so future packets from that host never reach the controller.

---

## Network Topology

```
h1 (10.0.0.1 | 00:00:00:00:00:01)  ← Authorised
h2 (10.0.0.2 | 00:00:00:00:00:02)  ← Authorised
h3 (10.0.0.3 | 00:00:00:00:00:03)  ← Authorised      ── s1 ── [POX Controller]
h4 (10.0.0.4 | 00:00:00:00:00:04)  ← UNAUTHORISED
```

All hosts connect to a single OVS switch (`s1`) running OpenFlow 1.0.

---

## SDN / OpenFlow Design

### Controller Logic (`access_control.py`)

| Event | Action |
|---|---|
| Switch connects | Controller registers and starts listening |
| `PacketIn` from **unauthorised** src MAC | Log BLOCKED event; install proactive DROP rule (priority 100, idle_timeout 120s) |
| `PacketIn` from **authorised** src, unknown dst | Log ALLOWED; flood packet |
| `PacketIn` from **authorised** src, known dst | Log ALLOWED; install forwarding rule (priority 10, idle_timeout 30s); forward |

### Flow Rule Priority Scheme

| Priority | Description |
|---|---|
| 100 | Proactive DROP for unauthorised MACs |
| 10 | Per-flow forwarding rules (learned switch) |

### Match–Action Examples

**Block unauthorised host (h4):**
```
match:  dl_src = 00:00:00:00:00:04
action: DROP
```

**Forward known authorised flow:**
```
match:  dl_src=00:00:00:00:00:01, dl_dst=00:00:00:00:00:02
action: OUTPUT: port 2
```

---

## File Structure

```
sdn_access_control/
├── access_control.py        # POX controller (core logic)
├── topology.py              # Mininet topology + automated tests
├── README.md                # This file
└── screenshots/
    ├── flow_table.png       # ovs-ofctl dump-flows output
    ├── pingall.png          # pingall result
    ├── h1_ping_h2.png       # authorized ping success
    ├── h4_blocked.png       # unauthorized ping blocked
    └── pox_logs.png         # POX controller logs
```

---

## Setup & Execution

### Prerequisites

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install mininet openvswitch-switch -y
sudo apt install git -y
```

### Step 1 — Clone POX Controller

```bash
cd ~
git clone https://github.com/noxrepo/pox
cd pox
touch ext/__init__.py
```

### Step 2 — Copy Controller File into POX

```bash
cp access_control.py ~/pox/ext/
```

### Step 3 — Start POX Controller (Terminal 1)

```bash
cd ~/pox
python3 pox.py access_control
```

Expected output:
```
INFO:access_control: Access Control System Ready
INFO:access_control: Whitelisted: h1, h2, h3
INFO:access_control: Blocked: h4 (unauthorized)
INFO:core:POX 0.7.0 (gar) is up.
```

### Step 4 — Start Mininet Topology (Terminal 2)

```bash
sudo python3 topology.py
```

The script automatically runs all test scenarios and then drops into the Mininet CLI.

---

## Manual Testing in Mininet CLI

```bash
# Check installed flow rules
sh ovs-ofctl dump-flows s1

# Test all hosts (h4 row should show X)
pingall

# Authorized ping - should succeed
h1 ping -c 3 h2

# Unauthorized ping - should be blocked
h4 ping -c 3 h1
```

---

## Expected Output

### Test Scenario 1 — Authorised hosts communicate
```
h1 → h2: 3 packets transmitted, 3 received, 0% packet loss
h2 → h3: 3 packets transmitted, 3 received, 0% packet loss
h3 → h1: 3 packets transmitted, 3 received, 0% packet loss
```

### Test Scenario 2 — Unauthorised host blocked
```
h4 → h1: 3 packets transmitted, 0 received, 100% packet loss
h4 → h2: 3 packets transmitted, 0 received, 100% packet loss
```

### Test Scenario 3 — iperf throughput (authorised path)
```
[ 1] 0.0-10.0 sec   6.25 MBytes   5.24 Mbits/sec   0% loss
```

### Regression Test — Policy consistency
```
h1 → h2: 0% packet loss  (authorized path still works)
h4 → h3: 100% packet loss (unauthorized still blocked)
```

---

## Proof of Execution

### Flow Table (`sh ovs-ofctl dump-flows s1`)

![ss1](screenshots/ss1.png)

Key entry showing h4 drop rule:
```
priority=100, dl_src=00:00:00:00:00:04 actions=drop
```

### pingall Result

![ss2](screenshots/ss2.png)

```
h1 -> h2 h3 X
h2 -> h1 h3 X
h3 -> h1 h2 X
h4 -> X  X  X
```

### Authorized Ping — h1 → h2

![ss3](screenshots/ss3.png)

### Unauthorized Ping — h4 → h1 (Blocked)

![ss4](screenshots/ss4.png)

### POX Controller Logs

![ss5](screenshots/ss5.png)

---

## Key Concepts Demonstrated

- **Controller–switch interaction** via OpenFlow 1.0 PacketIn / FlowMod messages
- **Match–action flow rules** with explicit priority, idle timeout, and drop actions
- **Proactive rule installation** — once an unauthorised host is seen, a drop rule is pushed so the controller is not bothered again
- **Learning switch** behaviour layered on top of access control for authorised hosts
- **Regression testing** — automated re-verification that the policy is consistent after initial rule installation

---

## References

1. POX SDN Controller — https://github.com/noxrepo/pox
2. OpenFlow 1.0 Specification — https://opennetworking.org
3. Mininet Walkthrough — https://mininet.org/walkthrough/
4. OVS dump-flows — https://www.openvswitch.org/support/dist-docs/ovs-ofctl.8.txt
