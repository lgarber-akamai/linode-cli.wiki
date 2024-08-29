# linode-cli firewalls create (Create a firewall)



Creates a Firewall to filter network traffic

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-firewalls

## Samples

```shell
linode-cli firewalls create \
  --label example-firewall \
  --rules.outbound_policy ACCEPT \
  --rules.inbound_policy DROP \
  --rules.inbound '[{"protocol": "TCP", "ports": "22, 80, 8080, 443", "addresses": {"ipv4": ["192.0.2.0/24", "198.51.100.2/32"], "ipv6": ["2001:DB8::/128"]}, "action": "ACCEPT"}]' \
  --rules.outbound '[{"protocol": "TCP", "ports": "49152-65535", "addresses": {"ipv4": ["192.0.2.0/24", "198.51.100.2/32"],"ipv6": ["2001:DB8::/128"]}, "action": "DROP", "label": "outbound-rule123", "description": "An example outbound rule description."}]'
```





## Arguments

* `--created` - [b]Filterable[/], [b]Read-only[/] When this Firewall was created.

* `--devices.linodes` - An array of Linode IDs. A Firewall Device is created for each ID.

* `--devices.nodebalancers` - An array containing a NodeBalancer ID. A Firewall Device is created for the ID.

- Only one NodeBalancer can be assigned to a Firewall at a time.
- Firewalls only apply to inbound TCP traffic to NodeBalancers.

* `--id` - [b]Filterable[/], [b]Read-only[/] The Firewall's unique ID.

* `--label` - [b]Filterable[/] The Firewall's label, for display purposes only.

Firewall labels have the following constraints:

  - Must begin and end with an alphanumeric character.
  - May only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]) or periods ([italic deep_pink3 on grey15].[/]).
  - Cannot have two hyphens ([italic deep_pink3 on grey15]--[/]), underscores ([italic deep_pink3 on grey15]__[/]) or periods ([italic deep_pink3 on grey15]..[/]) in a row.
  - Must be between 3 and 32 characters.
  - Must be unique.

* `--rules.inbound` - The inbound rules for the firewall, as a JSON array.

* `--rules.inbound_policy` - The default behavior for inbound traffic. This setting can be overridden by [updating](https://techdocs.akamai.com/linode-api/reference/put-firewall-rules) the [italic deep_pink3 on grey15]inbound.action[/] property of the Firewall Rule.

* `--rules.outbound` - The outbound rules for the firewall, as a JSON array.

* `--rules.outbound_policy` - The default behavior for outbound traffic. This setting can be overridden by [updating](https://techdocs.akamai.com/linode-api/reference/put-firewall-rules) the [italic deep_pink3 on grey15]outbound.action[/] property of the Firewall Rule.

* `--status` - [b]Read-only[/] The status of this Firewall.

  - When a Firewall is first created its status is [italic deep_pink3 on grey15]enabled[/].
  - RUn the [Update a firewall](https://techdocs.akamai.com/linode-api/reference/put-firewall) operation to set a Firewall's status to [italic deep_pink3 on grey15]enabled[/] or [italic deep_pink3 on grey15]disabled[/].
  - RUn the [Delete a firewall](https://techdocs.akamai.com/linode-api/reference/delete-firewall) operation to delete a Firewall.

* `--tags` - [b]Filterable[/] An array of tags applied to this object. Tags are for organizational purposes only.

* `--updated` - [b]Filterable[/], [b]Read-only[/] When this Firewall was last updated.



