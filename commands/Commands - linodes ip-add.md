# linode-cli linodes ip-add (Allocate an IPv4 address)



Allocates a public or private IPv4 address to a Linode

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-add-linode-ip

## Samples

```shell
linode-cli linodes ip-add 123 \
  --type ipv4 \
  --public true
```





## Arguments

* `--public` - Whether to create a public or private IPv4 address.

* `--type` - The type of address you are allocating. Only IPv4 addresses may be allocated through this operation.



