# linode-cli networking ip-add (Allocate an IP address)



Allocates a new IPv4 Address on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-allocate-ip

## Samples

```shell
linode-cli networking ip-add \
  --type ipv4 \
  --public true \
  --linode_id 123
```





## Arguments

* `--linode_id` - The ID of a Linode you have access to that this address will be allocated to.

* `--public` - Whether to create a public or private IPv4 address.

* `--type` - The type of address you are requesting. Only IPv4 addresses may be allocated through this operation.



