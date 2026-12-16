# AZ-104 Lab 20b — Longest Prefix Match, UDRs and NVA Troubleshooting

## 1. Lab Overview

This hands-on lab demonstrates how Azure selects network routes using Longest Prefix Match (LPM), how User-Defined Routes (UDRs) interact with system routes, and how to diagnose routing problems using Azure Network Watcher and Azure CLI.

The lab also investigates blackhole routing, Network Virtual Appliances (NVAs), IP forwarding, next-hop selection and the impact of a deallocated NVA on network routing.

## 2. Learning Objectives

- Understand IPv4 addressing and CIDR notation.
- Understand Longest Prefix Match.
- Differentiate system routes and user-defined routes.
- Understand route selection and route precedence.
- Configure and investigate blackhole routes.
- Differentiate blackhole routes from Network Security Groups.
- Investigate effective routes.
- Verify NIC IP forwarding.
- Troubleshoot an unavailable Network Virtual Appliance.
- Use Azure Network Watcher Next Hop.
- Execute Azure CLI commands using Azure Cloud Shell.
- Reduce Azure costs by deallocating virtual machines.

## 3. Lab Environment

| Resource | Configuration |
|---|---|
| Resource Group | RG-az104-networking |
| Virtual Network address space | 10.20.0.0/16 |
| Client VM 01 | vm-client-01 |
| Client VM 01 private IP | 10.20.1.4 |
| Client VM 02 | vm-client-02 |
| Client VM 02 private IP | 10.20.2.4 |
| Network Virtual Appliance VM | snet-nva |
| NVA private IP | 10.20.3.4 |
| NVA NIC | snet-nva342 |
| Client 01 NIC | vm-client-01724 |
| Client 02 NIC | vm-client-02321 |
| Administration environment | Azure Cloud Shell — Bash |
| Diagnostic service | Azure Network Watcher |

## 4. Network Architecture

```text
Azure Virtual Network
10.20.0.0/16
│
├── Client Subnet 01
│   └── vm-client-01
│       10.20.1.4
│
├── Client Subnet 02
│   └── vm-client-02
│       10.20.2.4
│
└── NVA Subnet
    └── snet-nva
        10.20.3.4
        IP Forwarding: Enabled
```

User-defined routes determine whether matching traffic remains within the virtual network, is directed towards the NVA, is discarded or uses the Internet next hop.

## 5. Understanding Longest Prefix Match

IPv4 addresses consist of 32 bits divided into four octets. Each octet contains eight bits.

CIDR notation specifies how many consecutive bits, starting from the left, represent the network prefix.

| Prefix | Network bits | Remaining bits | Total addresses |
|---|---:|---:|---:|
| /0 | 0 | 32 | 4,294,967,296 |
| /8 | 8 | 24 | 16,777,216 |
| /16 | 16 | 16 | 65,536 |
| /18 | 18 | 14 | 16,384 |
| /24 | 24 | 8 | 256 |
| /32 | 32 | 0 | 1 |

Azure normally selects the most specific matching destination prefix.

For example, consider the following routes:

| Destination prefix | Address range |
|---|---|
| 10.20.1.4/32 | 10.20.1.4 only |
| 10.20.1.0/24 | 10.20.1.0–10.20.1.255 |
| 10.20.0.0/16 | 10.20.0.0–10.20.255.255 |
| 10.0.0.0/8 | 10.0.0.0–10.255.255.255 |
| 0.0.0.0/0 | All IPv4 addresses |

### Expected route selection

| Destination IP | Longest matching prefix |
|---|---|
| 10.20.1.4 | 10.20.1.4/32 |
| 10.20.1.10 | 10.20.1.0/24 |
| 10.20.2.4 | 10.20.0.0/16 |
| 10.30.5.10 | 10.0.0.0/8 |
| 8.8.8.8 | 0.0.0.0/0 |

These results assume the listed routes are active and applicable.

A /32 route is not automatically selected for every destination. All 32 bits must match the destination IP address.

## 6. Route Precedence

When applicable routes have identical address prefixes, Azure generally uses the following order:

1. User-defined route.
2. BGP route.
3. System route.

Certain Azure system routes, including service endpoint routes, have special precedence rules.

Route prefix length and route source are separate concepts.

A more specific matching route generally takes precedence over a less specific route, regardless of the route source.

## 7. Understanding Blackhole Routes

A blackhole route deliberately discards traffic matching a destination prefix.

Azure supports this behavior through a user-defined route with the next-hop type set to None.

Example:

```text
Destination prefix: 10.20.5.0/24
Next-hop type: None
```

Test destination:

```text
10.20.5.10
```

The destination prefix does not need to correspond to an existing subnet, virtual machine or other deployed Azure resource.

Azure evaluates the destination IP address against the configured prefix. If the blackhole route is selected, the traffic is discarded.

### Blackhole Route vs Network Security Group

| Feature | Blackhole route | NSG |
|---|---|---|
| Primary purpose | Routing control | Traffic filtering |
| Decision | Destination prefix | Security rules |
| Action | Discard matching traffic | Allow or deny |
| Protocol filtering | No | Yes |
| Port filtering | No | Yes |
| Source filtering | Not through the route prefix | Yes |
| Stateful filtering | No | Yes |

A blackhole route is a routing decision, whereas an NSG is a security filtering mechanism.

## 8. Inspecting Effective Routes

Effective routes show the routes applicable to a network interface, including system routes, user-defined routes and propagated routes where available.

### Azure CLI command

```bash
az network nic show-effective-route-table \
  --resource-group RG-az104-networking \
  --name vm-client-01724 \
  --output table
```

### Command explanation

- `az network nic`: Manages Azure network interfaces.
- `show-effective-route-table`: Displays effective routes.
- `--resource-group`: Specifies the resource group.
- `--name`: Specifies the network interface.
- `--output table`: Displays the results in table format.

The output includes the route source, state, address prefix, next-hop type and next-hop IP address.

The screenshots demonstrate active user-defined routes and system routes marked as invalid where overridden.

### Screenshot — Effective routes and route precedence

![Effective routes and route precedence](screenshots/Effective-Routes-System-and-UDR-Precedence.png)

### Screenshot — Specific route prefixes

![Specific route prefixes](screenshots/Effective-Routes-Specific-Prefixes.png)

## 9. Verifying Virtual Network Routing

Azure Network Watcher Next Hop was used to investigate traffic between the two client virtual machines.

```bash
az network watcher show-next-hop \
  --resource-group RG-az104-networking \
  --vm vm-client-01 \
  --source-ip 10.20.1.4 \
  --dest-ip 10.20.2.4 \
  --output json
```

Observed next-hop type:

```json
{
  "nextHopType": "VirtualNetwork"
}
```

The result indicates that Azure selects virtual network routing for the tested destination.

### Screenshot — Virtual Network next hop

![Virtual Network next hop](screenshots/Network-Watcher-Virtual-Network-Next-Hop.png)

## 10. Investigating NVA Routing Failure

A diagnostic test was performed from Client VM 01 towards destination 10.30.5.10.

```bash
az network watcher show-next-hop \
  --resource-group RG-az104-networking \
  --vm vm-client-01 \
  --source-ip 10.20.1.4 \
  --dest-ip 10.30.5.10 \
  --output json
```

Observed result:

```json
{
  "nextHopIpAddress": "10.20.3.4",
  "nextHopType": "None"
}
```

The result indicated a routing problem requiring further investigation.

### Screenshot — Initial diagnosis

![Initial diagnosis](screenshots/Initial-Network-Watcher-NVA-Route-Diagnosis.png)

### Screenshot — Next-hop failure

![Next-hop failure](screenshots/Network-Watcher-Next-Hop-Failure.png)

## 11. Verifying NIC IP Forwarding

The next troubleshooting step was to inspect the network interfaces and verify whether IP forwarding was enabled on the NVA.

```bash
az network nic list \
  --resource-group RG-az104-networking \
  --query "[].{Name:name,PrivateIP:ipConfigurations[0].privateIPAddress,IPForwarding:enableIPForwarding}" \
  --output table
```

### Observed results

| NIC | Private IP | IP Forwarding |
|---|---|---|
| snet-nva342 | 10.20.3.4 | True |
| vm-client-01724 | 10.20.1.4 | False |
| vm-client-02321 | 10.20.2.4 | False |

IP forwarding was correctly enabled on the NVA network interface.

For a Linux-based NVA, forwarding must also be enabled and configured appropriately within the operating system.

An example Linux verification command is:

```bash
sysctl net.ipv4.ip_forward
```

Expected value:

```text
net.ipv4.ip_forward = 1
```

This Linux command is included as a supplementary verification step; the supplied screenshots establish NIC-level forwarding.

### Screenshot — NIC IP forwarding

![NIC IP forwarding](screenshots/NVA-NIC-IP-Forwarding-Verification.png)

## 12. Investigating Virtual Machine Power States

After verifying NIC IP forwarding, the virtual machine power states were inspected.

```bash
az vm list \
  --resource-group RG-az104-networking \
  --show-details \
  --query "[].{Name:name,PowerState:powerState,PrivateIP:privateIps}" \
  --output table
```

### Observed results

| Virtual machine | Power state | Private IP |
|---|---|---|
| snet-nva | VM deallocated | 10.20.3.4 |
| vm-client-01 | VM running | 10.20.1.4 |
| vm-client-02 | VM running | 10.20.2.4 |

The NVA was deallocated while both client virtual machines were running.

This identified an important infrastructure availability problem. A deallocated NVA cannot forward network traffic.

### Screenshot — NVA power-state diagnosis

![NVA power-state diagnosis](screenshots/NVA-Power-State-Diagnosis.png)

## 13. Starting the Network Virtual Appliance

The NVA was started using Azure CLI.

```bash
az vm start \
  --resource-group RG-az104-networking \
  --name snet-nva
```

### Screenshot — Starting the NVA

![Starting the NVA](screenshots/Starting-Deallocated-NVA.png)

## 14. Verifying Routing After NVA Restart

The previous Next Hop diagnostic was repeated.

```bash
az network watcher show-next-hop \
  --resource-group RG-az104-networking \
  --vm vm-client-01 \
  --source-ip 10.20.1.4 \
  --dest-ip 10.30.5.10 \
  --output json
```

Observed result:

```json
{
  "nextHopIpAddress": "10.20.3.4",
  "nextHopType": "VirtualAppliance"
}
```

### Before and after comparison

| Condition | Next-hop type |
|---|---|
| Before starting NVA | None |
| After starting NVA | VirtualAppliance |

The diagnostic result changed after the NVA was started.

This demonstrated the importance of checking the availability of the next-hop resource during routing troubleshooting.

### Screenshot — NVA restart verification

![NVA restart verification](screenshots/NVA-Restart-Virtual-Appliance-Verification.png)

## 15. Verifying NVA Routing From Both Client VMs

An additional test was performed from Client VM 02.

```bash
az network watcher show-next-hop \
  --resource-group RG-az104-networking \
  --vm vm-client-02 \
  --source-ip 10.20.2.4 \
  --dest-ip 10.20.1.10 \
  --output json
```

Observed result:

```json
{
  "nextHopIpAddress": "10.20.3.4",
  "nextHopType": "VirtualAppliance"
}
```

### Comparison

| Source | Destination | Next-hop type | Next-hop IP |
|---|---|---|---|
| 10.20.1.4 | 10.30.5.10 | VirtualAppliance | 10.20.3.4 |
| 10.20.2.4 | 10.20.1.10 | VirtualAppliance | 10.20.3.4 |

Both tested paths selected the NVA as their next hop.

Network Watcher Next Hop verifies routing decisions. It does not independently establish successful end-to-end connectivity.

### Screenshot — Both client VMs

![Both client VMs](screenshots/NVA-Next-Hop-Verification-Both-Client-VMs.png)

## 16. Verifying the Internet Next Hop

An Internet destination was tested from Client VM 02.

```bash
az network watcher show-next-hop \
  --resource-group RG-az104-networking \
  --vm vm-client-02 \
  --source-ip 10.20.2.4 \
  --dest-ip 8.8.8.8 \
  --output json
```

Observed result:

```json
{
  "nextHopType": "Internet"
}
```

The destination did not match the more specific private destination prefixes in the example route set.

The applicable default route was therefore selected.

An Internet next hop does not automatically guarantee outbound Internet connectivity. An appropriate outbound connectivity mechanism and security configuration are also required.

### Screenshot — Internet next hop and VM deallocation

![Internet next hop and VM deallocation](screenshots/Internet-Next-Hop-and-Bulk-VM-Deallocation.png)

## 17. Understanding Azure CLI Query and Output Parameters

Several Azure CLI commands used JMESPath queries to extract relevant information.

| Parameter | Purpose |
|---|---|
| --query | Filters and transforms command output |
| --output table | Displays tabular results |
| --output json | Displays structured JSON |
| --output tsv | Displays tab-separated values |
| --show-details | Retrieves additional VM information |
| --source-ip | Specifies the source IP address |
| --dest-ip | Specifies the destination IP address |
| --ids | Identifies resources using Azure resource IDs |

The expression:

```bash
--query "[].id" -o tsv
```

extracts resource IDs without the additional JSON formatting.

The expression:

```bash
[].{Name:name,Status:powerState}
```

creates a customized output containing resource names and power states.

## 18. Resource Deallocation and Cost Management

All three virtual machines were deallocated at the end of the lab.

The bulk deallocation command used resource IDs returned by an embedded Azure CLI command.

A simplified equivalent is:

```bash
az vm deallocate \
  --ids $(az vm list \
    --resource-group RG-az104-networking \
    --query "[].id" \
    --output tsv)
```

The inner command retrieves all virtual machine resource IDs in the resource group.

The outer command deallocates those virtual machines.

The original command also specified the resource group in the outer command, resulting in a warning that the resource-group parameter was ignored because resource IDs were supplied.

## 19. Verifying Resource Deallocation

```bash
az vm list \
  --resource-group RG-az104-networking \
  --show-details \
  --query "[].{Name:name,Status:powerState}" \
  --output table
```

### Final observed state

| Virtual machine | Status |
|---|---|
| snet-nva | VM deallocated |
| vm-client-01 | VM deallocated |
| vm-client-02 | VM deallocated |

Deallocation stops VM compute charges. Managed disks, certain public IP addresses and other separately billed resources can continue generating costs.

### Screenshot — Final deallocation verification

![Final deallocation verification](screenshots/VM-Deallocation-Status-Verification.png)

## 20. Troubleshooting Methodology

The troubleshooting process followed a structured approach:

1. Inspect effective routes.
2. Identify the selected destination route.
3. Use Network Watcher Next Hop.
4. Investigate unexpected routing results.
5. Verify the NVA network interface.
6. Verify IP forwarding.
7. Inspect virtual machine power states.
8. Start the unavailable NVA.
9. Repeat the original diagnostic.
10. Test additional traffic paths.
11. Verify Internet next-hop selection.
12. Deallocate virtual machines and verify their final state.

## 21. Key Technical Lessons

- Longest Prefix Match evaluates the destination IP address.
- IPv4 addresses contain 32 bits, not 32 bytes.
- Each IPv4 octet contains eight bits.
- A /32 route matches one IPv4 address.
- A /0 route matches every IPv4 destination.
- A blackhole route does not require an existing destination resource.
- Route selection and NSG filtering are different mechanisms.
- Effective routes reveal the applicable routing configuration.
- NIC IP forwarding is essential for an NVA forwarding traffic.
- Operating system forwarding must also be configured.
- A deallocated NVA cannot forward traffic.
- Azure Network Watcher Next Hop is a routing diagnostic tool.
- A valid next hop does not guarantee successful connectivity.
- VM deallocation helps control Azure compute costs.

## 22. German–English Technical Vocabulary

| English | German |
|---|---|
| Longest Prefix Match | Längste Präfixübereinstimmung |
| Destination IP address | Ziel-IP-Adresse |
| Source IP address | Quell-IP-Adresse |
| Address prefix | Adresspräfix |
| Route table | Routingtabelle |
| User-defined route | Benutzerdefinierte Route |
| System route | Systemroute |
| Effective routes | Effektive Routen |
| Next hop | Nächster Hop |
| Blackhole route | Blackhole-Route |
| Packet forwarding | Paketweiterleitung |
| Network interface | Netzwerkschnittstelle |
| Network Virtual Appliance | Virtuelle Netzwerk-Appliance |
| Network Security Group | Netzwerksicherheitsgruppe |
| Troubleshooting | Fehlerbehebung |
| Route precedence | Routenvorrang |
| Deallocated | Zuordnung aufgehoben |
| Default route | Standardroute |

## 23. Microsoft Learn References

- [Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Azure Network Watcher Next Hop](https://learn.microsoft.com/en-us/azure/network-watcher/next-hop-overview)
- [Diagnose virtual machine routing problems](https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-routing-problem)
- [Azure CLI Network Watcher commands](https://learn.microsoft.com/en-us/cli/azure/network/watcher)
- [Azure CLI virtual machine commands](https://learn.microsoft.com/en-us/cli/azure/vm)

## 24. Conclusion

This lab provided practical experience with Azure routing, Longest Prefix Match, user-defined routes, blackhole routing and Network Virtual Appliance troubleshooting.

By examining effective routes, verifying NIC configurations, investigating virtual machine availability and repeating diagnostic tests, I developed a structured approach to identifying and resolving Azure routing problems.

The lab strengthened my understanding of Azure networking and practical troubleshooting as part of my AZ-104 preparation and cloud infrastructure engineering journey.

## Screenshots

Effective Routes — System and UDR Precedence[Effective Routes](screenshots/Effective-Routes-System-and-UDR-Precedence.png)

Effective Routes — Specific Prefixes[Specific Prefixes](screenshots/Effective-Routes-Specific-Prefixes.png)

Network Watcher — Virtual Network Next Hop[Virtual Network Next Hop](screenshots/Network-Watcher-Virtual-Network-Next-Hop.png)

Initial NVA Route Diagnosis[NVA Route Diagnosis](screenshots/Initial-Network-Watcher-NVA-Route-Diagnosis.png)

Network Watcher — Next Hop Failure[Next Hop Failure](screenshots/Network-Watcher-Next-Hop-Failure.png)

NVA NIC — IP Forwarding Verification[IP Forwarding](screenshots/NVA-NIC-IP-Forwarding-Verification.png)

NVA Power State Diagnosis[NVA Power State](screenshots/NVA-Power-State-Diagnosis.png)

Starting the Deallocated NVA[Starting NVA](screenshots/Starting-Deallocated-NVA.png)

NVA Restart — Virtual Appliance Verification[NVA Restart](screenshots/NVA-Restart-Virtual-Appliance-Verification.png)

NVA Next Hop Verification From Both Client VMs[Next Hop Verification](screenshots/NVA-Next-Hop-Verification-Both-Client-VMs.png)

Internet Next Hop and Bulk VM Deallocation[Internet Next Hop and Bulk VM Deallocation](screenshots/Internet-Next-Hop-and-Bulk-VM-Deallocation.png)

Final VM Deallocation Status Verification[VM Deallocation](screenshots/VM-Deallocation-Status-Verification.png)


**Lab status: Completed — routing diagnostics and VM deallocation verified.**