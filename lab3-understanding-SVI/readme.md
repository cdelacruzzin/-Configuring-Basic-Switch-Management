# Lab 5 — Understanding the SVI (Switch Virtual Interface)

## Objective

Understand how a Layer 2 switch obtains a management IP address using a Switch Virtual Interface (SVI).

This lab demonstrates how switches use logical VLAN interfaces for management-plane communication instead of assigning IP addresses directly to physical switchports.

---

## Topology

### Devices

- 1 Cisco switch
- 2 PCs

### Logical Layout

```text
PC1 ──────── Switch ──────── PC2
```

---

## Technologies and Concepts

- Switch Virtual Interface (SVI)
- VLAN 1 management interface
- Layer 2 switch management
- IP addressing
- Interface operational states
- Management-plane communication
- ICMP ping verification

---

## Lab Tasks

### 1. Configure VLAN 1 SVI

Enter the VLAN 1 interface configuration mode.

```cisco
interface vlan 1
```

---

### 2. Assign Management IP Address

Configure the switch management IP address and subnet mask.

Example:

```cisco
ip address 192.168.10.2 255.255.255.0
```

---

### 3. Enable the SVI

Enable the interface.

```cisco
no shutdown
```

---

### 4. Configure PC IP Addresses

Assign both PCs addresses within the same subnet.

### Example Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| Switch SVI | 192.168.10.2 | 255.255.255.0 |
| PC1 | 192.168.10.10 | 255.255.255.0 |
| PC2 | 192.168.10.11 | 255.255.255.0 |

---

### 5. Verify Connectivity

### Ping from PC to Switch

From PC1:

```bash
ping 192.168.10.2
```

Expected Result:

- Successful replies from the switch

---

### Ping from Switch to PC

From the switch:

```cisco
ping 192.168.10.10
```

Expected Result:

- Successful ICMP responses from PC1

---

### 6. Shut Down VLAN 1 Interface

Disable the SVI.

```cisco
interface vlan 1
shutdown
```

---

### 7. Observe Interface Failure

Verify that management connectivity fails.

Expected observations:

- Ping failures
- SVI operational state changes
- Remote management loss

---

### 8. Re-enable the Interface

Restore management functionality.

```cisco
interface vlan 1
no shutdown
```

---

## Full Example Configuration

```cisco
enable
configure terminal

hostname SW1

interface vlan 1
 ip address 192.168.10.2 255.255.255.0
 no shutdown

end
```

---

## Useful Verification Commands

### Verify Interface Status

```cisco
show ip interface brief
```

Expected:

```text
Vlan1     192.168.10.2    YES manual    up    up
```

---

### Verify VLAN Status

```cisco
show vlan brief
```

---

### Test Connectivity

```cisco
ping 192.168.10.10
```

---

## Expected Results

### Before Shutdown

- PCs successfully ping the switch
- Switch successfully pings PCs
- VLAN 1 SVI shows `up/up`

### After Shutdown

- Management connectivity fails
- Pings fail
- VLAN 1 interface state changes

### After Re-enabling

- Connectivity restored
- Interface returns to operational state

---

## Key Concepts Learned

### What Is an SVI?

A Switch Virtual Interface (SVI) is a logical Layer 3 interface associated with a VLAN.

SVIs allow Layer 2 switches to:

- receive management traffic
- support remote administration
- respond to IP-based communication

---

### Why Physical Switchports Do Not Use IP Addresses

Layer 2 switchports forward Ethernet frames and normally do not operate as routed interfaces.

Instead:

- the SVI acts as the switch’s management interface
- the switch behaves similarly to a host device for management traffic

---

### Management-Plane IP Addressing

The management IP address allows administrators to:

- ping the switch
- access Telnet or SSH
- use HTTPS management
- remotely administer the device

---

### Interface Operational States

An interface may have multiple operational states:

| State | Meaning |
|---|---|
| `administratively down` | Interface manually shut down |
| `down` | Physical or VLAN operational issue |
| `up/up` | Fully operational |

---

## Troubleshooting Notes

### SVI Remains Down

Possible causes:

- no active ports in VLAN 1
- no connected devices
- physical interfaces are down

---

### Cannot Ping the Switch

Possible causes:

- incorrect IP addressing
- incorrect subnet mask
- VLAN 1 interface shut down
- PC not in same subnet

---

### Interface Shows Administratively Down

Fix:

```cisco
interface vlan 1
no shutdown
```

---

## Skills Demonstrated

- Cisco SVI configuration
- Layer 2 switch management
- IP addressing and subnetting
- VLAN interface administration
- Interface state verification
- ICMP connectivity testing
- Basic operational troubleshooting