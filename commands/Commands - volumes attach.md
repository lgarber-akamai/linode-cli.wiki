# linode-cli volumes attach (Attach a volume)



Attaches a Volume on your Account to an existing Linode on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-attach-volume

## Samples

```shell
linode-cli volumes attach 12345 \
  --linode_id 12346 \
  --config_id 23456
```





## Arguments

* `--config_id` - The ID of the Linode Config to include this Volume in. Must belong to the Linode referenced by [italic deep_pink3 on grey15]linode_id[/]. If not given, the last booted Config will be chosen.

* `--linode_id` - The ID of the Linode to attach the volume to.

* `--persist_across_boots` - Defaults to true, if false is provided, the Volume will not be attached to the Linode Config. In this case more than 8 Volumes may be attached to a Linode if a Linode has 16GB of RAM or more. The number of volumes that can be attached is equal to the number of GB of RAM that the Linode has, up to a maximum of 64. [italic deep_pink3 on grey15]config_id[/] should not be passed if this is set to false and linode_id must be passed. The Linode must be running.



