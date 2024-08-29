# linode-cli firewalls update (Update a firewall)



Updates information for a Firewall

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-firewall

## Samples

```shell
linode-cli firewalls update 123 \
  --status disabled
```





## Arguments

* `--label` - [b]Filterable[/] The Firewall's label, for display purposes only.

Firewall labels have the following constraints:

  - Must begin and end with an alphanumeric character.
  - May only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]) or periods ([italic deep_pink3 on grey15].[/]).
  - Cannot have two hyphens ([italic deep_pink3 on grey15]--[/]), underscores ([italic deep_pink3 on grey15]__[/]) or periods ([italic deep_pink3 on grey15]..[/]) in a row.
  - Must be between 3 and 32 characters.
  - Must be unique.

* `--status` - The status to be applied to this Firewall.

 - When a Firewall is first created its status is [italic deep_pink3 on grey15]enabled[/].
 - Run the [Delete a firewall](https://techdocs.akamai.com/linode-api/reference/delete-firewall) operation to delete a Firewall.

* `--tags` - [b]Filterable[/] An array of tags applied to this object. Tags are for organizational purposes only.



