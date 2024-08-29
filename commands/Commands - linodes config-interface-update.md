# linode-cli linodes config-interface-update (Update a configuration profile interface)



Updates a `vpc` or `public` purpose Interface for this Configuration Profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-linode-config-interface

## Samples

```shell
linode-cli linodes config-interface-update $linodeId $configId $interfaceId \
  --primary true \
  --ipv4.vpc "10.0.1.2" \
  --ipv4.nat_1_1 "203.0.113.2"
```





## Arguments

* `--ip_ranges` - An array of IPv4 CIDR VPC Subnet ranges that are routed to this Interface.

- Array items are only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- This must be empty for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Addresses in submitted ranges must not already be actively assigned.
- Submitting values replaces any existing values.
- Submitting an empty array removes any existing values.
- Omitting this property results in no change to existing values.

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

* `--primary` - The primary Interface is configured as the default route to the Linode.

Each Configuration Profile can have up to one [italic deep_pink3 on grey15]"primary": true[/] Interface at a time.

Must be [italic deep_pink3 on grey15]false[/] for [italic deep_pink3 on grey15]vlan[/] type Interfaces.

If no Interface is configured as the primary, the first non-[italic deep_pink3 on grey15]vlan[/] type Interface in the [italic deep_pink3 on grey15]interfaces[/] array is automatically treated as the primary Interface.



