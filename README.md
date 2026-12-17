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

