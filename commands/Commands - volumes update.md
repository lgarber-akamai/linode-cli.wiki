# linode-cli volumes update (Update a volume)



Updates a Volume that you have permission to `read_write`

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-volume

## Samples

```shell
linode-cli volumes update 12345 \
  --label my_volume
```





## Arguments

* `--created` - [b]Read-only[/] When this Volume was created.

* `--filesystem_path` - [b]Read-only[/] The full filesystem path for the Volume based on the Volume's label. Path is /dev/disk/by-id/scsi-0Linode[i]Volume[/] + Volume label.

* `--hardware_type` - [b]Read-only[/] The storage type of this Volume.

* `--id` - [b]Read-only[/] The unique ID of this Volume.

* `--label` - [b]Filterable[/] The Volume's label is for display purposes only.

* `--linode_id` - If a Volume is attached to a specific Linode, the ID of that Linode will be displayed here.

* `--linode_label` - [b]Read-only[/] If a Volume is attached to a specific Linode, the label of that Linode will be displayed here.

* `--region` - [b]Read-only[/] The unique ID of this Region.

* `--size` - The Volume's size, in GiB.

* `--status` - [b]Read-only[/] The current status of the volume.  Can be one of:

  - [italic deep_pink3 on grey15]creating[/] - the Volume is being created and is not yet available
    for use.
  - [italic deep_pink3 on grey15]active[/] - the Volume is online and available for use.
  - [italic deep_pink3 on grey15]resizing[/] - the Volume is in the process of upgrading
    its current capacity.

* `--tags` - [b]Filterable[/] An array of Tags applied to this object.  Tags are for organizational purposes only.

* `--updated` - [b]Read-only[/] When this Volume was last updated.



