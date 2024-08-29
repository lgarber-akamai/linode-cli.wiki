# linode-cli linodes clone (Clone a Linode)



You can clone your Linode's existing Disks or Configuration profiles to another Linode on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-clone-linode-instance

## Samples

```shell
linode-cli linodes clone 123 \
  --linode_id 124 \
  --region us-east \
  --type g6-standard-2 \
  --label cloned-linode \
  --backups_enabled true \
  --placement_group.id 528 \
  --disks 25674 \
  --configs 23456 \
  --private_ip true \
  --metadata.user_data I2Nsb3VkLWNvbmZpZw==
```





## Arguments

* `--backups_enabled` - If this field is set to [italic deep_pink3 on grey15]true[/], the created Linode will automatically be enrolled in the Linode Backup service. This will incur an additional charge. Pricing is included in the response from [List types](https://techdocs.akamai.com/linode-api/reference/get-linode-types).

- Can only be included when cloning to a new Linode.

* `--configs` - An array of configuration profile IDs.

- If the [italic deep_pink3 on grey15]configs[/] parameter __is not provided__, then __all configuration profiles and their associated disks will be cloned__ from the source Linode. Any disks specified by the [italic deep_pink3 on grey15]disks[/] parameter will also be cloned.
- __If an empty array is provided__ for the [italic deep_pink3 on grey15]configs[/] parameter, then __no configuration profiles (nor their associated disks) will be cloned__ from the source Linode. Any disks specified by the [italic deep_pink3 on grey15]disks[/] parameter will still be cloned.
- __If a non-empty array is provided__ for the [italic deep_pink3 on grey15]configs[/] parameter, then __the configuration profiles specified in the array (and their associated disks) will be cloned__ from the source Linode. Any disks specified by the [italic deep_pink3 on grey15]disks[/] parameter will also be cloned.

* `--disks` - An array of disk IDs.

- If the [italic deep_pink3 on grey15]disks[/] parameter __is not provided__, then __no extra disks will be cloned__ from the source Linode. All disks associated with the configuration profiles specified by the [italic deep_pink3 on grey15]configs[/] parameter will still be cloned.
- __If an empty array is provided__ for the [italic deep_pink3 on grey15]disks[/] parameter, then __no extra disks will be cloned__ from the source Linode. All disks associated with the configuration profiles specified by the [italic deep_pink3 on grey15]configs[/] parameter will still be cloned.
- __If a non-empty array is provided__ for the [italic deep_pink3 on grey15]disks[/] parameter, then __the disks specified in the array will be cloned__ from the source Linode, in addition to any disks associated with the configuration profiles specified by the [italic deep_pink3 on grey15]configs[/] parameter.

* `--group` - A label used to group Linodes for display. Linodes are not required to have a group.

* `--label` - The label to assign this Linode when cloning to a new Linode.

- Can only be provided when cloning to a new Linode.
- Defaults to [italic deep_pink3 on grey15]linode[/].

* `--linode_id` - If an existing Linode is the target for the clone, the ID of that Linode. The existing Linode must have enough resources to accept the clone.

* `--metadata.user_data` - Base64-encoded [cloud-config](https://www.linode.com/docs/products/compute/compute-instances/guides/metadata-cloud-config/) data.

Cannot be modified after provisioning. To update, use either the [Clone a Linode](https://techdocs.akamai.com/linode-api/reference/post-clone-linode-instance) or [Rebuild a Linode](https://techdocs.akamai.com/linode-api/reference/post-rebuild-linode-instance) operations.

Must not be included when cloning to an existing Linode.

Unencoded data must not exceed 65535 bytes, or about 16kb encoded.

* `--placement_group.id` - The placement group's ID. You need to provide it for all operations impacting it.

* `--private_ip` - If true, the created Linode will have private networking enabled and assigned a private IPv4 address.

- Can only be provided when cloning to a new Linode.

* `--region` - This is the Region where the Linode will be deployed. To view all available Regions you can deploy to, run [List regions](https://techdocs.akamai.com/linode-api/reference/get-regions).

- Region can only be provided and is required when cloning to a new Linode.

* `--type` - A Linode's Type determines what resources are available to it, including disk space, memory, and virtual cpus. The amounts available to a specific Linode are returned as [italic deep_pink3 on grey15]specs[/] on the Linode object.

To view all available Linode Types you can deploy with, run [List types](https://techdocs.akamai.com/linode-api/reference/get-linode-types).

- Type can only be provided and is required when cloning to a new Linode.



