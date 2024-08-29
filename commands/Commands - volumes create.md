# linode-cli volumes create (Create a volume)



Creates a Volume on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-volume

## Samples

```shell
linode-cli volumes create \
  --label my-volume \
  --size 20 \
  --linode_id 12346 \
  --no-defaults
```





## Arguments

* `--config_id` - When creating a Volume attached to a Linode, the ID of the Linode Config to include the new Volume in. This Config must belong to the Linode referenced by [italic deep_pink3 on grey15]linode_id[/]. Must [i]not[/] be provided if [italic deep_pink3 on grey15]linode_id[/] is not sent. If a [italic deep_pink3 on grey15]linode_id[/] is sent without a [italic deep_pink3 on grey15]config_id[/], the volume will be attached:

  - to the Linode's only config if it only has one config.
  - to the Linode's last used config, if possible.

If no config can be selected for attachment, an error will be returned.

* `--label` - The Volume's label, which is also used in the [italic deep_pink3 on grey15]filesystem_path[/] of the resulting volume.

* `--linode_id` - The Linode this volume should be attached to upon creation. If not given, the volume will be created without an attachment.

* `--region` - The Region to deploy this Volume in. This is only required if a linode_id is not given.

* `--size` - The initial size of this volume, in GB.  Be aware that volumes may only be resized up after creation.

* `--tags` - [b]Filterable[/] An array of Tags applied to this object.  Tags are for organizational purposes only.



