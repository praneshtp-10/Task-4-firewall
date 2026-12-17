# Task 4: Firewall Setup on Windows

I used Windows Defender Firewall to block inbound traffic on TCP port 23 (Telnet).

## What I did

1. Opened Windows Defender Firewall with Advanced Security (`wf.msc`).
2. Checked the existing inbound and outbound rules.
3. Created an inbound rule called "Block Telnet Port 23" (TCP, port 23, Block).
4. Verified the rule in PowerShell:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Get-NetFirewallPortFilter
```

5. Tried connecting to port 23 from PowerShell:

```powershell
Test-NetConnection <target-ip> -Port 23
```

## Result

The connection failed, but the ping also failed with "DestinationHostUnreachable". This means the machine could not be reached at all, so this test does not prove that my rule blocked the connection.

SSH (port 22) was not added because that step is for Linux.

## How a firewall filters traffic

It checks each connection against its rules, such as direction, protocol, port, address and program, then allows or blocks it. On my system, inbound traffic with no matching rule is blocked and outbound traffic is allowed.

## Why block Telnet

Telnet sends everything, including passwords, as plain text. SSH is the safer choice.

## Screenshots

Private details are hidden. See the `screenshots` folder.

## Interview questions

1. **What is a firewall?** Software or hardware that allows or blocks network traffic based on rules.
2. **Stateful vs stateless?** A stateful firewall remembers connections, so replies are matched to them. A stateless one checks every packet on its own.
3. **Inbound and outbound rules?** Inbound rules control connections coming in. Outbound rules control connections going out.
4. **How does UFW simplify things?** It gives short commands like `ufw allow 22/tcp` instead of long iptables rules.
5. **Why block port 23?** Telnet sends passwords and data as plain text.
6. **Common mistakes?** Allowing too much, leaving old rules, ignoring outbound traffic and not testing rules.
7. **How does it improve security?** It reduces the ports and services others can reach.
8. **What is NAT?** Network Address Translation changes IP addresses as traffic passes, so many private devices can share one public IP.
