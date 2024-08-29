# linode-cli linodes config-interface-add (Add a configuration profile interface)



Creates and appends a single Interface to the end of the `interfaces` array for an existing Configuration Profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-linode-config-interface

## Samples

```shell
linode-cli linodes config-interface-add $linodeId $configId \
  --purpose vpc \
  --primary false \
  --subnet_id 101 \
  --ipv4.vpc "10.0.1.2" \
  --ipv4.nat_1_1 "203.0.113.2"
```





## Arguments

* `--active` - Returns [italic deep_pink3 on grey15]true[/] if the Interface is in use, meaning that Compute Instance has been booted using the Configuration Profile to which the Interface belongs. Otherwise returns [italic deep_pink3 on grey15]false[/].

* `--id` - [b]Read-only[/] The unique ID representing this Interface.

* `--ip_ranges` - An array of IPv4 CIDR VPC Subnet ranges that are routed to this Interface.

- Array items are only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- This must be empty for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Addresses in submitted ranges must not already be actively assigned.
- Submitting values replaces any existing values.
- Submitting an empty array removes any existing values.
- Omitting this property results in no change to existing values.

* `--ipam_address` - This Network Interface's private IP address in Classless Inter-Domain Routing (CIDR) notation.

For [italic deep_pink3 on grey15]vlan[/] purpose Interfaces:

- Must be unique among the Linode's Interfaces to avoid conflicting addresses.
- Should be unique among devices attached to the VLAN to avoid conflict.
- The Linode is configured to use this address for the associated Interface upon reboot if Network Helper is enabled. If Network Helper is disabled, the address can be enabled with [manual static IP configuration](https://www.linode.com/docs/guides/manual-network-configuration/).

For [italic deep_pink3 on grey15]public[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

For [italic deep_pink3 on grey15]vpc[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

* `--ipv4.nat_1_1` - The 1:1 NAT IPv4 address, used to associate a public IPv4 address with the VPC Subnet IPv4 address assigned to this Interface.

- Only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns [italic deep_pink3 on grey15]null[/] if no 1:1 NAT is set for a [italic deep_pink3 on grey15]vpc[/] type Interface.
- Returns an empty string ([italic deep_pink3 on grey15]""[/]) for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Setting this value to [italic deep_pink3 on grey15]any[/] enables the Linode's assigned public IPv4 address on this Interface and establishes a 1:1 NAT between the public IPv4 and VPC Subnet IPv4 addresses.
- Setting the value to a specific public IPv4 address that is assigned to the Linode enables a 1:1 NAT between that address and the VPC Subnet IPv4 address.
- The public IPv4 address can't be shared with another Linode.
- If omitted, set to [italic deep_pink3 on grey15]null[/], or set to an empty string ([italic deep_pink3 on grey15]""[/]), no 1:1 NAT is established.

[b]Note[/]. When creating a new compute-instance, you can't set this to a specific IPv4 address. When a new compute instance is created, the network establishes a public IPv4 address for it. Since this address doesn't exist yet, you can't include a custom IPv4 address to change it. Once your compute instances is created, you can [update your configuration profile interface](https://www.linode.com/docs/api/linode-instances/#configuration-profile-interface-update) to change the [italic deep_pink3 on grey15]nat[i]1[/]1[/] address.

* `--ipv4.vpc` - The VPC Subnet IPv4 address for this Interface.

- Only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns an empty string ([italic deep_pink3 on grey15]""[/]) for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Must not already be actively assigned as an address or within a range to any Linodes.
- Must not be the first two or last two addresses in the Subnet IPv4 Range.
- If omitted, a valid address within the Subnet IPv4 range is automatically assigned.

* `--label` - [b]Filterable[/] The name of this Interface.

For [italic deep_pink3 on grey15]vlan[/] purpose Interfaces:

- Required.
- Must be unique among the Linode's Interfaces (a Linode cannot be attached to the same VLAN multiple times).
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).
- If the VLAN label is new, a VLAN is created. Up to 10 VLANs can be created in each data center region. To view your active VLANs, run the [List VLANs](https://techdocs.akamai.com/linode-api/reference/get-vlans) operation.

For [italic deep_pink3 on grey15]public[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

For [italic deep_pink3 on grey15]vpc[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

* `--primary` - The primary Interface is configured as the default route to the Linode.

Each Configuration Profile can have up to one [italic deep_pink3 on grey15]"primary": true[/] Interface at a time.

Must be [italic deep_pink3 on grey15]false[/] for [italic deep_pink3 on grey15]vlan[/] type Interfaces.

If no Interface is configured as the primary, the first non-[italic deep_pink3 on grey15]vlan[/] type Interface in the [italic deep_pink3 on grey15]interfaces[/] array is automatically treated as the primary Interface.

* `--purpose` - The type of Interface.

- [italic deep_pink3 on grey15]public[/]
  - Only one [italic deep_pink3 on grey15]public[/] Interface per Linode can be defined.
  - The Linode's default public IPv4 address is assigned to the [italic deep_pink3 on grey15]public[/] Interface.
  - A Linode must have a public Interface in the first/eth0 position to be reachable via the public internet upon boot without additional system configuration. If no [italic deep_pink3 on grey15]public[/] Interface is configured, the Linode is not directly reachable via the public internet. In this case, access can only be established via [LISH](https://www.linode.com/docs/products/compute/compute-instances/guides/lish/) or other Linodes connected to the same VLAN or VPC.

- [italic deep_pink3 on grey15]vlan[/]
  - Configuring a [italic deep_pink3 on grey15]vlan[/] purpose Interface attaches this Linode to the VLAN with the specified [italic deep_pink3 on grey15]label[/].
  - The Linode is configured to use the specified [italic deep_pink3 on grey15]ipam_address[/], if any.

- [italic deep_pink3 on grey15]vpc[/]
  - Configuring a [italic deep_pink3 on grey15]vpc[/] purpose Interface attaches this Linode to the existing VPC Subnet with the specified [italic deep_pink3 on grey15]subnet_id[/].
  - When the Interface is activated, the Linode is configured to use an IP address from the range in the assigned VPC Subnet. See [italic deep_pink3 on grey15]ipv4.vpc[/] for more information.

* `--subnet_id` - The [italic deep_pink3 on grey15]id[/] of the VPC Subnet for this Interface.

In requests, this value is used to assign a Linode to a VPC Subnet.

- Required for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns [italic deep_pink3 on grey15]null[/] for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Once a VPC Subnet is assigned to an Interface, it cannot be updated.
- The Linode must be rebooted with the Interface's Configuration Profile to complete assignment to a VPC Subnet.

* `--vpc_id` - [b]Read-only[/] The [italic deep_pink3 on grey15]id[/] of the VPC configured for this Interface. Returns [italic deep_pink3 on grey15]null[/] for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.



