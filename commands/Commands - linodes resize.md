# linode-cli linodes resize (Resize a Linode)



Resizes a Linode you have the `read_write` permission to a different Type

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-resize-linode-instance

## Samples

```shell
linode-cli linodes resize 123 \
  --type g6-standard-2
```





## Arguments

* `--allow_auto_disk_resize` - Automatically resize disks when resizing a Linode. When resizing down to a smaller plan your Linode's data must fit within the smaller disk size.

* `--migration_type` - Type of migration used in moving to a new host or Linode type.

[italic deep_pink3 on grey15]warm[/]: the Linode will not power down until the migration is complete.
Warm migrations are not available for DC migrations.

[italic deep_pink3 on grey15]cold[/]: the Linode will be powered down and migrated. When the migration
is complete, the Linode will be powered on.

* `--type` - The ID representing the Linode Type.



