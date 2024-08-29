# linode-cli vpcs subnet-update (Update a VPC subnet)



Update a VPC Subnet

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-vpc-subnet

## Samples

```shell
linode-cli vpcs subnet-update $vpcId \
  --label cool-vpc-subnet
```





## Arguments

* `--label` - [b]Filterable[/] The VPC Subnet's label, for display purposes only.

- Must be unique among the VPC's Subnets.
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).



