# Lab 02 - SSH management and a legacy key-exchange problem

## Goal

Stop depending on the console cable: give the switch a management IP and manage it over SSH from my PC.

## 1. Management IP on the SVI

```
configure terminal
hostname SW1
no ip domain-lookup
enable secret <removed>
interface vlan 1
 ip address dhcp
 no shutdown
end
write memory
show ip interface brief
```

The T-Mobile gateway handed Vlan1 the address **192.168.12.149/24**.

`no ip domain-lookup` stops the switch from treating every typo as a hostname and hanging on "Translating...".

## 2. SSH configuration

```
configure terminal
ip domain-name lab.local
crypto key generate rsa modulus 2048
ip ssh version 2
username admin privilege 15 secret <removed>
line vty 0 15
 transport input ssh
 login local
end
write memory
```

| Part | Why |
|---|---|
| `ip domain-name` + `crypto key generate rsa` | SSH needs an RSA key pair; the key is named hostname.domain |
| `username ... secret` | Local user for login |
| `line vty 0 15` | The 16 remote-access lines |
| `transport input ssh` | SSH only, no Telnet (Telnet is unencrypted) |
| `login local` | Authenticate against the local user database |

## 3. The problem

From Windows:

```
ssh admin@192.168.12.149
Unable to negotiate with 192.168.12.149 port 22: no matching key exchange method found.
Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1
```

On the switch:

```
%SSH-3-NO_MATCH<img src="../photos/ssh-error.png" alt="SSH key exchange error" width="600">: No matching kex algorithm found
```

### Root cause

- IOS 15.2(7)E2 only offers **SHA1-based** key-exchange methods.
- The modern OpenSSH client in Windows 11 **disables SHA1 key exchange by default** because SHA1 is considered weak.
- The client and server had no algorithm in common, so the handshake failed before login.

This is a common issue with older network gear in real environments.

## 4. The fix

Allow the legacy algorithms for this host only:

```
ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa admin@192.168.12.149
```

To avoid typing that every time, I created `C:\Users\<user>\.ssh\config` (no file extension):

```
Host sw1
    HostName 192.168.12.149
    User admin
    KexAlgorithms +diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
```

Now `ssh sw1` connects directly.

Scoping the exception to one host keeps SHA1 disabled for every other SSH connection.

## 5. Verification

```
SW1#show users
    Line       User       Host(s)              Idle       Location
   0 con 0                idle                 00:05:31
*  1 vty 0     admin      idle                 00:00:00 192.168.12.122
```
<img src="../photos/show users.png" alt="SSH session verified with show users" width="600">
Two sessions: the console cable (`con 0`) and my SSH session from the PC (`vty 0`).

## 6. Extra finding

`show version` reported **"The password-recovery mechanism is disabled."** The previous owner had turned it off, which means a forgotten password could only be recovered by wiping the config. I turned it back on:

```
configure terminal
service password-recovery
end
write memory
```

## Takeaways

- SSH on IOS needs a hostname, a domain name and an RSA key before it works.
- Read the error: "Their offer" told me exactly which algorithms the switch supported.
- Make legacy-crypto exceptions per host, not globally.
- Always check the prompt (`PS C:\>` vs `SW1#`) before typing a command.

