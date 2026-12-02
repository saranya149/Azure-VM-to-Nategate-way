# Azure NAT Gateway with an AlmaLinux Private VM

A hands-on Azure networking lab that gives a **private VM (no public IP)** secure **outbound-only** internet access using an **Azure NAT Gateway**, with a **jumpbox** used for SSH access.

---

## 1. What is a NAT Gateway?

A **NAT Gateway** is a fully managed Azure networking service that provides **outbound internet connectivity** for resources in a subnet. Private VMs can reach the internet (updates, packages, APIs) through one or more **static public IPs**, while the internet **cannot initiate connections** back to them.

---

## 2. Requirements

| Item | Value used in this lab |
|---|---|
| Azure subscription | Azure subscription 1 (free trial / credits) |
| Region | Canada Central |
| Resource group | `saranya-rg` |
| Virtual network | `saranya-vnet` – `10.0.0.0/16` |
| Subnets | `default` 10.0.0.0/24, `saranya-public-subnet` 10.0.1.0/24, `saranya-private-subnet` 10.0.2.0/24 |
| NSGs | `saranya-public-nsg`, `saranya-private-nsg` |
| Jumpbox VM | `jumpbox-1` – AlmaLinux 9.7, Standard D2s v3, Zone 1, has a public IP |
| Private VM | `saranya-private-vm` – AlmaLinux 9.7, Standard D2s v3, Zone 1, **no public IP** (10.0.0.5) |
| NAT Gateway | `saranya-natgateway` – Standard SKU |
| NAT public IP | `saranya-natgateway-ip` – Standard SKU, Static, IPv4 |
| Client tools | Command Prompt / terminal with an SSH client |

---

## 3. Architecture

```
                         Internet
                            ^
                            | outbound only (static IP)
                    +---------------+
                    |  NAT Gateway  |  <-- saranya-natgateway
                    | + Public IP   |
                    +-------+-------+
                            |
+---------------------------|-----------------------------+
| VNet: saranya-vnet (10.0.0.0/16)                        |
|                           |                             |
|   Public subnet           |       Private subnet        |
|   +--------------+   SSH  |   +--------------------+    |
|   |  jumpbox-1   |--------+-->| saranya-private-vm |    |
|   |  (Public IP) |            |  (No Public IP)    |    |
|   +--------------+            +--------------------+    |
|   NSG: SSH, HTTP, RDP, ICMP   NSG: SSH, ICMP            |
+---------------------------------------------------------+
        ^
        | SSH from admin PC
```

---

## 4. Implementation Steps

1. **Create resource group** `saranya-rg` in Canada Central.
2. **Create virtual network** `saranya-vnet` with address space `10.0.0.0/16`.
3. **Create subnets**: `saranya-public-subnet` (10.0.1.0/24) and `saranya-private-subnet` (10.0.2.0/24, *private subnet* enabled – no default outbound access).
4. **Create NSGs**
   - `saranya-public-nsg`: allow SSH (22), HTTP (80), RDP (3389), ICMP (ping).
   - `saranya-private-nsg`: allow SSH (22) and ICMP.
5. **Create the jumpbox VM** (`jumpbox-1`, AlmaLinux) with a public IP and the public NSG.
6. **Create the private VM** (`saranya-private-vm`, AlmaLinux) with **Public IP = None** and the private NSG.
7. **Test before NAT**: SSH to the jumpbox, then SSH to the private VM using its private IP and check outbound connectivity.
8. **Create a public IP** `saranya-natgateway-ip` (Standard, Static).
9. **Create the NAT Gateway** `saranya-natgateway` (Standard SKU), attach the public IP, and **associate it with the subnet** that hosts the private VM.
10. **Test after NAT** (see Verification).

---

## 5. Verification

```bash
# From your PC
ssh <username>@<jumpbox-public-ip>
sudo -i

# From the jumpbox, hop to the private VM
ssh <username>@10.0.0.5
sudo -i
hostname -I              # shows private IP only

# Check outbound public IP
curl ifconfig.me
```

**Expected result:** the IP returned by `curl ifconfig.me` must match the public IP shown on the NAT Gateway's public IP resource (`saranya-natgateway-ip`).

Other checks used in the lab:

```bash
curl google.com          # HTTP outbound works (TCP)
yum update               # package updates work
```

> **Note:** Azure NAT Gateway supports **TCP and UDP only**. `ping` (ICMP) to internet addresses does not work through a NAT Gateway, so use `curl` to verify outbound access.

> **Important:** The NAT Gateway only applies to VMs whose NIC is in the subnet it is associated with. Make sure the private VM is deployed in (or moved to) that subnet, otherwise the VM keeps using Azure's default outbound IP and `curl ifconfig.me` will not match the NAT IP.

---

## 6. Use Cases

- Private VMs / backend servers that need **OS updates and package installs** without a public IP.
- Applications that must call external APIs from a **fixed, whitelisted static IP**.
- **Database or application tiers** in a 3-tier architecture that should never be reachable from the internet.
- **AKS / VM Scale Set** workloads with high outbound connection volume.
- Meeting **security and compliance** requirements (no direct inbound exposure).
- Replacing **default outbound access**, which Azure is retiring for new subnets (private subnets become the default).

---

## 7. Advantages

- **Secure** – no inbound connections from the internet; VMs keep no public IP.
- **Static outbound IP** – easy to whitelist with partners and third-party services.
- **Fully managed** – no VM or appliance to patch, scale or maintain.
- **Highly scalable** – supports many outbound connections via SNAT port allocation across attached IPs.
- **Highly available** – built-in resiliency within the platform, no single instance to fail.
- **Simple to set up** – attach to a subnet and all VMs in it use it automatically.
- **Predictable behaviour** – takes precedence over other outbound methods for its subnet.
- **Configurable idle timeout** (4–120 minutes).

---

## 8. Disadvantages

- **Outbound only** – cannot be used for inbound traffic; a load balancer or public IP is still needed for that.
- **Additional cost** – charged per hour plus per GB of data processed, along with the public IP cost.
- **TCP/UDP only** – ICMP (ping) is not supported.
- **Zonal vs zone-redundant limits** – Standard SKU is zonal (or no zone); zone redundancy needs StandardV2.
- **One NAT Gateway per subnet** – a subnet cannot use multiple NAT gateways.
- **Cannot be used with Basic SKU** public IPs or load balancers.
- **No traffic filtering/inspection** – it only translates addresses; use NSGs or Azure Firewall for control.
- **Regional scope** – tied to a single VNet/region; cross-region needs separate gateways.
- **Idle connection resets** – flows idle longer than the timeout are dropped.

---

## 9. Security Best Practices

- Restrict SSH/RDP source to **your own IP** instead of `Any`.
- Prefer **SSH key authentication** over passwords.
- Use **Azure Bastion** instead of a public jumpbox in production.
- Remove RDP (3389) rules for Linux VMs.

---

## 10. Cleanup

Delete the resource group to avoid charges:

```bash
az group delete --name saranya-rg --yes --no-wait
```

(Also delete `demo-rg` if the NAT public IP was created there.)

---

## 11. Key Learnings

- How public and private subnets differ in Azure.
- How a jumpbox provides controlled access to private VMs.
- How a NAT Gateway provides secure, static, outbound-only internet access.
- How to verify NAT behaviour using `curl ifconfig.me`.

---

**Author:** Saranya T · [GitHub](https://github.com/saranya149)
