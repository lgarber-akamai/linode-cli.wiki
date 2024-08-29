# linode-cli vpcs update (Update a VPC)



Update an existing VPC

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-vpc

## Samples

```shell
linode-cli vpcs update $vpcId \
  --description "A description of my VPC."
  --label cool-vpc
```





## Arguments

* `--description` - A written description to help distinguish the VPC.

* `--label` - [b]Filterable[/] The VPC's label, for display purposes only.

- Needs to be unique among the Account's VPCs.
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).



