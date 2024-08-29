# linode-cli networking v6-range-create (Create an IPv6 range)



Creates an IPv6 Range and assigns it based on the provided Linode or route target IPv6 SLAAC address

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-ipv6-range

## Samples

```shell
linode-cli networking v6-range-create \
  --linode_id 123 \
  --prefix_length 64
```





## Arguments

* `--linode_id` - The ID of the Linode to assign this range to. The SLAAC address for the provided Linode is used as the range's [italic deep_pink3 on grey15]route_target[/].

- [b]Required[/] if [italic deep_pink3 on grey15]route_target[/] is omitted from the request.

- Mutually exclusive with [italic deep_pink3 on grey15]route_target[/]. Submitting values for both properties in a request results in an error.

* `--prefix_length` - The prefix length of the IPv6 range.

* `--route_target` - The IPv6 SLAAC address to assign this range to.

- [b]Required[/] if [italic deep_pink3 on grey15]linode_id[/] is omitted from the request.

- Mutually exclusive with [italic deep_pink3 on grey15]linode_id[/]. Submitting values for both properties in a request results in an error.

- [b]Note[/]. Omit the [italic deep_pink3 on grey15]/128[/] prefix length of the SLAAC address when using this property.



