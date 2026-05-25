# -Configuring-Basic-Switch-Management
# Lab 2 — Telnet vs SSH Security Comparison

## Objective

Understand the security differences between Telnet and SSH by observing real network traffic during remote switch management sessions.

This lab demonstrates why Telnet is considered insecure and why SSH is the industry standard for secure remote administration.

---

## Tools Used

- Cisco Packet Tracer

---

## Topology

### Devices

- 1 Cisco switch
- 1 PC

### Logical Layout

```text
PC ───────── Switch
```

---

## Technologies and Concepts

- Telnet
- SSHv2
- RSA cryptography
- Local authentication
- VTY configuration
- Encrypted management traffic
- Plaintext protocol analysis
- Management-plane security

---

## Lab Tasks

### 1. Configure Telnet Access

Configure the switch to allow Telnet remote access.

Example:

```cisco
hostname SW1

username admin secret Cisco123!

line vty 0 4
 login local
 transport input telnet
```

---

### 2. Connect Remotely from the PC

From the PC terminal:

```bash
telnet <switch-ip>
```

Authenticate using the configured local credentials.

---

### 3. Capture Telnet Traffic

Use:

- Packet Tracer Simulation Mode

Observe the Telnet session traffic.

---

### 4. Analyze Captured Traffic

Observe that Telnet transmits data in plaintext.

Look for:

- visible usernames
- visible passwords
- readable CLI commands

Example observations:

```text
Username: admin
Password: Cisco123!
```

---

## Transition to SSH

### 5. Remove Telnet Access

Disable Telnet on the VTY lines.

Example:

```cisco
line vty 0 4
 transport input ssh
```

---

### 6. Configure SSH

Configure the required SSH settings.

### Configure Hostname

```cisco
hostname SW1
```

### Configure Domain Name

```cisco
ip domain-name lab.local
```

### Create Local User

```cisco
username admin privilege 15 secret Cisco123!
```

### Generate RSA Keys

```cisco
crypto key generate rsa
```

Recommended modulus size:

```text
1024
```

or:

```text
2048
```

---

### Configure SSH Version 2

```cisco
ip ssh version 2
```

---

### Configure VTY Authentication

```cisco
line vty 0 4
 login local
 transport input ssh
```

---

## SSH Verification

### Connect Using SSH

From the PC terminal:

```bash
ssh -l admin <switch-ip>
```

Authenticate using the local credentials.

---

### Capture SSH Traffic

Capture packets again using:

- Packet Tracer Simulation Mode

Observe that the traffic is encrypted.

---

## Telnet vs SSH Comparison

| Feature | Telnet | SSH |
|---|---|---|
| Encryption | No | Yes |
| Credentials Visible | Yes | No |
| Secure Remote Access | No | Yes |
| Traffic Readable | Yes | No |
| Modern Enterprise Usage | Rare | Standard |

---

## Useful Verification Commands

### Verify SSH Status

```cisco
show ip ssh
```

### View Active SSH Sessions

```cisco
show ssh
```

### Verify VTY Configuration

```cisco
show running-config | section line vty
```

---

## Expected Results

### Telnet

- Username visible in captures
- Password visible in captures
- Commands readable in plaintext

### SSH

- Credentials encrypted
- Session traffic unreadable
- Secure remote management established

---

## Key Concepts Learned

### Why Telnet Is Insecure

Telnet does not encrypt traffic.

Attackers capturing packets can easily view:

- usernames
- passwords
- device commands
- configuration information

---

### Why SSH Replaced Telnet

SSH provides:

- encryption
- secure authentication
- confidentiality
- integrity protection

This prevents attackers from reading management traffic.

---

### RSA Key Purpose

RSA keys are used during SSH session establishment to:

- identify the server
- establish encrypted communications
- support secure key exchange

Without RSA keys, SSH cannot operate properly.

---

### Management-Plane Security

Remote management protocols directly affect infrastructure security.

Secure management practices include:

- disabling Telnet
- using SSH only
- encrypting administrative traffic
- enforcing authentication controls

---

## Troubleshooting Notes

### SSH Connection Fails

Possible causes:

- RSA keys not generated
- hostname not configured
- domain name missing
- VTY lines not configured for SSH
- SSH version mismatch

---

### Telnet Still Works After SSH Configuration

Possible cause:

```cisco
transport input telnet ssh
```

Fix:

```cisco
transport input ssh
```

---

## Skills Demonstrated

- Cisco IOS remote access configuration
- Telnet deployment and analysis
- SSH secure configuration
- RSA key generation
- Traffic capture analysis
- Secure management-plane design
- Network security verification