# linode-cli service-transfers create (Request a service transfer)



Creates a transfer request for the specified services

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-service-transfer

## Samples

```shell
linode-cli service-transfers \
  create \
  --entities.linodes 111 \
  --entities.linodes 222
```





## Arguments

* `--entities.linodes` - An array containing the IDs of each of the Linodes included in this transfer.



