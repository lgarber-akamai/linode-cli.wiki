# linode-cli object-storage keys-update (Update an Object Storage key)



Updates an Object Storage key on your account

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-object-storage-key

## Samples

```shell
linode-cli object-storage keys-update \
  --keyId 12345
  --label "my-object-storage-key"
```





## Arguments

* `--label` - The label for the Object Storage key. Used for display purposes. Omit this to leave the [italic deep_pink3 on grey15]label[/] unchanged.

* `--regions` - Replace the current list of [italic deep_pink3 on grey15]regions[/] set in a specific key. Include an existing region to maintain it or leave it out to remove it. If you include new [italic deep_pink3 on grey15]regions[/] in the key, they can't be used to manage content in buckets in that specific region. You can grant these keys this access using [bucket policies](https://www.linode.com/docs/products/storage/object-storage/guides/bucket-policies/). Omit this to leave the existing list unchanged.

> 🚧
>
> You can't remove a [italic deep_pink3 on grey15]region[/] from a limited key's original [italic deep_pink3 on grey15]bucket_access[/] list. If you include the [italic deep_pink3 on grey15]regions[/] array in this operation, you need to include all existing [italic deep_pink3 on grey15]region[/] entries from the [italic deep_pink3 on grey15]bucket_access[/] array. Otherwise, the operation fails with an error. Run [Get an Object Storage key](https://techdocs.akamai.com/linode-api/reference/get-object-storage-key) to review current [italic deep_pink3 on grey15]region[/] entries in a limited key.



