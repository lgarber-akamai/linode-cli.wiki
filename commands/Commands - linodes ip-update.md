# linode-cli linodes ip-update (Update an IP address's RDNS for a Linode)



Updates the reverse DNS (RDNS) for a Linode's IP Address

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-linode-ip

## Samples

```shell
linode-cli linodes ip-update 123 \
  203.0.113.1 \
  --rdns test.example.org
```





## Arguments

* `--rdns` - The reverse DNS assigned to this address. For public IPv4 addresses, this will be set to a default value provided by Linode if not explicitly set.



