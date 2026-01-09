# iptables Firewall Configuration Guide

A simple guide to configure iptables firewall on Linux systems.

## Understanding iptables Basics

### Chains and Tables

**Chains:**
- `INPUT` - Incoming traffic to the server
- `OUTPUT` - Outgoing traffic from the server
- `FORWARD` - Traffic passing through the server (routing)

**Rules:**
- `-j ACCEPT` - Allow the traffic
- `-j DROP` - Silently block the traffic
- `-j REJECT` - Block and notify the sender

**Policy:**
- Default action when no rules match

## Step 1: View Current Rules

Check existing iptables configuration:

```bash
# List all rules
iptables -L

# List with line numbers
iptables -L --line-numbers

# List with more details
iptables -L -v
```

## Step 2: Set Default Policies

Set default DROP policy for security:

```bash
# Drop all incoming traffic by default
iptables -P INPUT DROP

# Drop all forwarded traffic by default
iptables -P FORWARD DROP

# Accept all outgoing traffic by default
iptables -P OUTPUT ACCEPT
```

**⚠️ Warning:** Be careful with default DROP policy! Always add loopback and SSH rules first to avoid locking yourself out.

## Step 3: Allow Loopback Traffic

Allow local connections (required for system functionality):

```bash
# Allow loopback interface
iptables -A INPUT -i lo -j ACCEPT
iptables -A OUTPUT -o lo -j ACCEPT
```

## Step 4: Allow SSH Access

Allow SSH on custom port (2034 in our case):

```bash
# Allow incoming SSH on port 2034
iptables -A INPUT -p tcp --dport 2034 -j ACCEPT

# Allow outgoing SSH responses
iptables -A OUTPUT -p tcp --sport 2034 -j ACCEPT
```

For standard SSH port (22):

```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A OUTPUT -p tcp --sport 22 -j ACCEPT
```

## Step 5: Allow Established Connections

Allow existing connections to continue:

```bash
# Allow established and related incoming connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow established and related outgoing connections
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

## Step 6: Allow Common Services (Optional)

### HTTP and HTTPS

```bash
# Allow HTTP (port 80)
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Allow HTTPS (port 443)
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

### DNS

```bash
# Allow DNS queries (UDP)
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
iptables -A INPUT -p udp --sport 53 -j ACCEPT

# Allow DNS queries (TCP)
iptables -A OUTPUT -p tcp --dport 53 -j ACCEPT
iptables -A INPUT -p tcp --sport 53 -j ACCEPT
```

### Ping (ICMP)

```bash
# Allow ping requests
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
iptables -A OUTPUT -p icmp --icmp-type echo-reply -j ACCEPT

# Allow ping responses
iptables -A OUTPUT -p icmp --icmp-type echo-request -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
```

## Step 7: Block Specific IPs (Optional)

Block malicious IP addresses:

```bash
# Block specific IP
iptables -A INPUT -s 192.168.1.100 -j DROP

# Block IP range
iptables -A INPUT -s 192.168.1.0/24 -j DROP
```

## Step 8: Save iptables Rules

Rules are lost on reboot unless saved.

### Ubuntu/Debian

```bash
# Install iptables-persistent
sudo apt install iptables-persistent

# Save current rules
sudo netfilter-persistent save

# Or manually
sudo iptables-save > /etc/iptables/rules.v4
```

### CentOS/RHEL

```bash
# Save rules
sudo service iptables save

# Or manually
sudo iptables-save > /etc/sysconfig/iptables
```

## Step 9: Test Your Configuration

Test before disconnecting:

```bash
# Test ping
ping 127.0.0.1

# Test from another terminal (don't close current session!)
ssh -p 2034 user@server_ip

# Check if HTTP works (if enabled)
curl -I http://your-server-ip
```

## Common iptables Commands

### View Rules

```bash
# List all rules
iptables -L

# List INPUT chain
iptables -L INPUT

# List with numbers
iptables -L --line-numbers

# Show packet counts
iptables -L -v
```

### Delete Rules

```bash
# Delete by line number
iptables -D INPUT 3

# Delete specific rule
iptables -D INPUT -p tcp --dport 80 -j ACCEPT

# Flush all rules (careful!)
iptables -F
```

### Insert Rules

```bash
# Insert at specific position
iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT
```

## Complete Example Configuration

Here's a complete basic firewall setup:

```bash
#!/bin/bash

# Flush existing rules
iptables -F
iptables -X

# Set default policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH (custom port 2034)
iptables -A INPUT -p tcp --dport 2034 -j ACCEPT

# Allow HTTP and HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow ping
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# Log dropped packets (optional)
iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables-dropped: " --log-level 7

# Save rules
netfilter-persistent save
```

Save this as `firewall-setup.sh`, make it executable, and run:

```bash
chmod +x firewall-setup.sh
sudo ./firewall-setup.sh
```

## Security Best Practices

### Rate Limiting

Protect against brute-force attacks:

```bash
# Limit SSH connections
iptables -A INPUT -p tcp --dport 2034 -m state --state NEW -m recent --set
iptables -A INPUT -p tcp --dport 2034 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
```

### Block Invalid Packets

```bash
# Drop invalid packets
iptables -A INPUT -m state --state INVALID -j DROP
```

### Protect Against SYN Floods

```bash
# Limit SYN packets
iptables -A INPUT -p tcp --syn -m limit --limit 1/s --limit-burst 3 -j ACCEPT
iptables -A INPUT -p tcp --syn -j DROP
```

## Troubleshooting

### Locked Out?

If you lose SSH access:
1. Access server through console (physical or cloud provider's web console)
2. Flush rules: `iptables -F`
3. Set policies to ACCEPT: `iptables -P INPUT ACCEPT`
4. Reconfigure carefully

### Check Logs

```bash
# View dropped packets
tail -f /var/log/syslog | grep iptables-dropped

# Or on CentOS/RHEL
tail -f /var/log/messages | grep iptables-dropped
```

### Test Specific Rule

```bash
# Test if port is open
telnet your-server-ip 2034

# Or use nmap
nmap -p 2034 your-server-ip
```

## iptables vs UFW vs firewalld

- **iptables**: Low-level, direct control, more complex
- **UFW** (Ubuntu): Simple frontend for iptables
- **firewalld** (CentOS/RHEL): Zone-based firewall with dynamic rules

This guide uses raw iptables for maximum control and portability.

## Quick Reference Card

| Action | Command |
|--------|---------|
| List rules | `iptables -L` |
| Allow port | `iptables -A INPUT -p tcp --dport PORT -j ACCEPT` |
| Block IP | `iptables -A INPUT -s IP -j DROP` |
| Delete rule | `iptables -D CHAIN RULE_NUM` |
| Flush all | `iptables -F` |
| Save rules | `netfilter-persistent save` |
| Restore rules | `iptables-restore < /etc/iptables/rules.v4` |

---

**⚠️ Important Reminders:**
- Always keep one SSH session open when testing
- Test rules before saving permanently
- Document your firewall configuration
- Review rules regularly
- Use rate limiting for public services
