
# Day 15 – Networking Concepts: DNS, IP, Subnets & Ports

## Objective

Understand the core networking concepts used by DevOps engineers, including DNS, IP addressing, CIDR, subnetting, and ports.

## Task 1: DNS – How Names Become IPs

### How does DNS work?

When I type `google.com` in a browser, the computer first checks its DNS cache. If the IP address is not cached, it sends a query to a DNS resolver.

The resolver finds the IP address of the domain and returns it to the computer. The browser then connects to that IP address and communicates with the website.

DNS works like the internet's phonebook because it converts domain names into IP addresses.

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| CNAME | Creates an alias from one domain name to another |
| MX | Specifies mail servers for a domain |
| NS | Specifies authoritative name servers for a domain |

### DNS Command

```bash
dig google.com
```

**Purpose:** Displays DNS information about a domain, including its A record and TTL.

### DNS Output Observation

From my previous DNS check using `nslookup`:

```text
Server:         10.255.255.254
Address:        10.255.255.254#53

Name:   google.com
Address: 142.250.118.139
```

Google resolved successfully to an IPv4 address.

**Note:** The `dig` command output and its exact A record TTL still need to be captured.

## Task 2: IP Addressing

### What is an IPv4 Address?

An IPv4 address is a 32-bit address used to identify a device on an IP network.

It is divided into four octets, separated by dots.

Example:

`192.168.1.10`

Each octet contains 8 bits and can have a value from 0 to 255.

### Public vs Private IP Addresses

| Type | Meaning | Example |
|---|---|---|
| Public IP | Routable on the public internet | `8.8.8.8` |
| Private IP | Used inside private networks | `192.168.1.10` |

Private IP addresses are not directly routable over the public internet. They are commonly used in home networks, offices, and AWS VPCs.

### Private IPv4 Ranges

| Range | CIDR |
|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` |

### Check IP Addresses

```bash
ip addr show
```

**Purpose:** Displays network interfaces and their assigned IP addresses.

**Observation from previous practice:**

My traceroute showed these network hops:

- `172.29.112.1`
- `172.20.10.1`

Both addresses belong to the private IPv4 range `172.16.0.0/12`.

My own IP address should be identified from the output of `ip addr show`.

## Task 3: CIDR & Subnetting

### What does /24 mean?

In `192.168.1.0/24`, `/24` means that the first 24 bits represent the network portion of the address.

The remaining 8 bits are available for host addresses.

### Why do we subnet?

Subnetting divides a large network into smaller networks.

It helps us:

- Organize devices and applications.
- Reduce unnecessary network traffic.
- Improve network security.
- Manage IP addresses efficiently.
- Separate application, database, and public-facing resources.

### CIDR Table

| CIDR | Subnet Mask | Total IPs | Usable Hosts |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /28 | 255.255.255.240 | 16 | 14 |

**Calculation:**

Total IP addresses = `2^(32 - prefix length)`

For a traditional IPv4 subnet, usable hosts are usually total IPs minus 2 because the network and broadcast addresses are reserved.

## Task 4: Ports – The Doors to Services

### What is a Port?

A port is a logical communication endpoint used by applications and services.

An IP address identifies a machine or network interface, while a port identifies a service or application running on that machine.

For example, a server may use port 80 for HTTP and port 443 for HTTPS.

### Common Ports

| Port | Service |
|---:|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 53 | DNS |
| 3306 | MySQL |
| 6379 | Redis |
| 27017 | MongoDB |

### Check Listening Ports

```bash
sudo ss -tulpn
```

**Purpose:** Displays listening TCP and UDP sockets along with process information.

### My Previous Listening Port Observations

From my previous `ss -tulpn` output:

| Port | Protocol | Service |
|---:|---|---|
| 53 | TCP/UDP | DNS resolver |
| 323 | UDP | Chrony time synchronization |

The DNS resolver was listening on port 53.

I also tested the DNS port:

```bash
nc -zv 127.0.0.53 53
```

Output:

```text
Connection to 127.0.0.53 53 port [tcp/domain] succeeded!
```

This confirmed that TCP connectivity to the local DNS resolver on port 53 was successful.

## Task 5: Putting It Together

### Scenario 1

**Command:**

```bash
curl http://myapp.com:8080
```

This command uses DNS to resolve `myapp.com` into an IP address. It then connects to port 8080 using TCP and sends an HTTP request.

The application must be listening on port 8080, and the network or firewall must allow the connection.

### Scenario 2

**Database address:**

`10.0.1.50:3306`

If my application cannot reach the database, I would first check:

1. Whether the database service is running.
2. Whether the database is listening on port 3306.
3. Whether the application can reach `10.0.1.50`.
4. Whether firewall rules or AWS Security Groups allow the connection.
5. Whether the database IP and port are configured correctly.

Useful commands:

```bash
ping 10.0.1.50
nc -zv 10.0.1.50 3306
```

## What I Learned

1. DNS converts domain names into IP addresses using different record types.
2. IPv4 addresses identify devices, while private IP ranges are used inside private networks.
3. CIDR and subnetting help divide networks and manage IP addresses efficiently.
4. Ports identify services running on a machine.
5. Networking troubleshooting requires checking DNS, IP connectivity, ports, services, and firewall rules.

## Day 15 Status

**Status:** Concepts documented. Practical DNS TTL and local IP observations should be added after running the commands.

**Main Learning:** Understanding DNS, IP addressing, CIDR, and ports is essential for troubleshooting applications and configuring networks in DevOps and AWS.
