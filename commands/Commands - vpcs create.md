# linode-cli vpcs create (Create a VPC)



Create a new VPC and optionally associated VPC Subnets

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-vpc

## Samples

```shell
linode-cli vpcs create \
  --description "A description of my VPC." \
  --label cool-vpc \
  --region us-east \
  --subnets.label cool-vpc-subnet \
  --subnets.ipv4 10.0.1.0/24
```





## Arguments

* `--created` - [b]Filterable[/], [b]Read-only[/] The date-time of VPC creation.

* `--description` - A written description to help distinguish the VPC.

* `--id` - [b]Filterable[/], [b]Read-only[/] The unique ID of the VPC.

* `--label` - [b]Filterable[/] The VPC's label, for display purposes only.

- Needs to be unique among the Account's VPCs.
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).

* `--region` - [b]Filterable[/] The Region for the VPC.

* `--subnets` - An object describing a VPC Subnet.

  * `--subnets.created` - [b]Filterable[/], [b]Read-only[/] The date-time of VPC Subnet creation.

  * `--subnets.id` - [b]Filterable[/], [b]Read-only[/] The unique ID of the VPC Subnet.

  * `--subnets.ipv4` - IPv4 range in CIDR canonical form.

- The range must belong to a private address space as defined in [RFC1918](https://datatracker.ietf.org/doc/html/rfc1918).
- Allowed prefix lengths: 1-29.
- The range must not overlap with 192.168.128.0/17.
- The range must not overlap with other Subnets on the same VPC.

  * `--subnets.label` - [b]Filterable[/] The VPC Subnet's label, for display purposes only.

- Must be unique among the VPC's Subnets.
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).

  * `--subnets.linodes` - 

    * `--subnets.linodes.id` - ID of a Linode assigned to the VPC Subnet.

    * `--subnets.linodes.interfaces` - 

      * `--subnets.linodes.interfaces.active` - Returns [italic deep_pink3 on grey15]true[/] if the Interface is in use, meaning that the Linode was powered on using the Configuration Profile to which the Interface belongs. Otherwise returns [italic deep_pink3 on grey15]false[/].

      * `--subnets.linodes.interfaces.id` - ID of the interface.

  * `--subnets.updated` - [b]Filterable[/], [b]Read-only[/] The date-time of the most recent VPC Subnet update.

* `--updated` - [b]Filterable[/], [b]Read-only[/] The date-time of the most recent VPC update.



