# linode-cli networking ip-update (Update an IP address's RDNS)



Sets RDNS on an IP Address

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-ip

## Samples

```shell
linode-cli networking ip-update \
  203.0.113.1 \
  --rdns "test.example.org"
```





## Arguments

* `--rdns` - The reverse DNS assigned to this address. For public IPv4 addresses, this will be set to a default value provided by Linode if not explicitly set.



