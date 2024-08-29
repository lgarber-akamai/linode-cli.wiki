# linode-cli object-storage keys-create (Create an Object Storage key)



Provisions a new Object Storage key for authenticating to the Object Storage S3 API

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-object-storage-keys

## Samples

```shell
linode-cli object-storage keys-create \
  --label "my-object-storage-key" \
  --bucket_access '[{"region": "ap-south", "bucket_name": "bucket-example-1", "permissions": "read_write" }]'
```





## Arguments

* `--bucket_access` - 

  * `--bucket_access.bucket_name` - The [italic deep_pink3 on grey15]label[/] set for a bucket that this key grants access to.

  * `--bucket_access.permissions` - The level of access the key grants to the specified [italic deep_pink3 on grey15]bucket_name[/]. Keys with [italic deep_pink3 on grey15]read_write[/] access can manage content in the [italic deep_pink3 on grey15]bucket_name[/], while [italic deep_pink3 on grey15]read_only[/] can be used to view content. See [Create an Object Storage key]((ref:post-object-storage-keys) for more details.

  * `--bucket_access.region` - The region where the [italic deep_pink3 on grey15]bucket_name[/] you want the key to access is located.

> 📘
>
> If you repeat the same [italic deep_pink3 on grey15]region[/] across objects, the response includes a single [italic deep_pink3 on grey15]s3_endpoint[/] for this region. Use it to access all [italic deep_pink3 on grey15]bucket_name[/] entries.

* `--label` - The label for the Object Storage key, for display purposes only.

* `--regions` - You can use a key to create new buckets in regions set in this array. But it can't be used to manage content in those buckets. See [Create an Object Storage key](https://techdocs.akamai.com/linode-api/reference/post-object-storage-keys) for more details.



