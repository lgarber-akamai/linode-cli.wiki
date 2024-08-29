# linode-cli firewalls rules-update (Update firewall rules)



Updates the inbound and outbound Rules for a Firewall

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-firewall-rules

## Samples

```shell
linode-cli firewalls rules-update 123 \
  --inbound '[{"action":"ACCEPT", "protocol": "TCP", "ports": "22, 80, 8080, 443", "addresses": {"ipv4": ["192.0.2.0/24", "198.51.100.2/32"], "ipv6": ["2001:DB8::/128"]}}]' \
  --outbound '[{"action":"DROP","protocol": "TCP", "ports": "49152-65535", "addresses": {"ipv4": ["192.0.2.0/24", "198.51.100.2/32"], "ipv6": ["2001:DB8::/128`"]}}]'
```





## Arguments

* `--inbound` - The inbound rules for the firewall, as a JSON array.

* `--inbound_policy` - The default behavior for inbound traffic. This setting can be overridden by [updating](https://techdocs.akamai.com/linode-api/reference/put-firewall-rules) the [italic deep_pink3 on grey15]inbound.action[/] property of the Firewall Rule.

* `--outbound` - The outbound rules for the firewall, as a JSON array.

* `--outbound_policy` - The default behavior for outbound traffic. This setting can be overridden by [updating](https://techdocs.akamai.com/linode-api/reference/put-firewall-rules) the [italic deep_pink3 on grey15]outbound.action[/] property of the Firewall Rule.



