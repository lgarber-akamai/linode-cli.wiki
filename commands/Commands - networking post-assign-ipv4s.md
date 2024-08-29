# linode-cli networking post-assign-ipv4s (Assign IPv4s to Linodes)



This operation is equivalent to [Assign IP addresses](https://techdocs

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-assign-ipv4s

## Samples

```shell
linode-cli networking ip-assign \
  --region us-east \
  --assignments.address 192.0.2.1 \
  --assignments.linode_id 123 \
  --assignments.address 2001:db8:3c4d:15::/64 \
  --assignments.linode_id 234
```





## Arguments

* `--assignments` - 

  * `--assignments.address` - The IPv4 address or IPv6 range for this assignment.

- Must be an IPv4 address or an IPv6 range you can access in the Region specified.
- IPv6 ranges must include a prefix length of [italic deep_pink3 on grey15]/56[/] or [italic deep_pink3 on grey15]/64[/], for example: [italic deep_pink3 on grey15]2001:db8:3c4d:15::/64[/].
- Assignment of an IPv6 range to a Linode updates the route target of the range to the assigned Linode's SLAAC address.
- May be a public or private address.

  * `--assignments.linode_id` - The ID of the Linode to assign this address to. The IP's previous Linode will lose this address, and must end up with at least one public address and no more than one private address once all assignments have been made.

* `--region` - The ID of the Region in which these assignments are to take place. All IPs and Linodes must exist in this Region.



