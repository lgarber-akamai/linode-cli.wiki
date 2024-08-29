# linode-cli networking post-share-ipv4s (Configure IPv4 sharing)



This operation is equivalent to [Share IP addresses](https://techdocs

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-share-ipv4s

## Samples

```shell
linode-cli networking ip-share \
  --linode_id 123 \
  --ips 192.0.2.1 \
  --ips 192.0.2.2
```





## Arguments

* `--ips` - A list of secondary Linode IPs to share with the primary Linode.

- Can include both IPv4 addresses and IPv6 ranges (omit /56 and /64 prefix lengths)
- Can include both private and public IPv4 addresses.
- You must have access to all of these addresses and they must be in the same Region as the primary Linode.
- Enter an empty array to remove all shared IP addresses.

* `--linode_id` - The ID of the primary Linode that the addresses will be shared with.



