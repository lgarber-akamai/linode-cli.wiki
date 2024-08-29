# linode-cli placement group-update (Update a placement group)



Change the `label` for a specific placement group

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-placement-group

## Samples

```shell
linode-cli placement update 528 \
  --label PG_Miami_failover_update
```





## Arguments

* `--label` - A unique name for the placement group. A placement group [italic deep_pink3 on grey15]label[/] has the following constraints:

- It needs to begin and end with an alphanumeric character.
- It can only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or periods ([italic deep_pink3 on grey15].[/]).



