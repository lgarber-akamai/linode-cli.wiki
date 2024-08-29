# linode-cli linodes migrate (Initiate a DC migration/pending host migration)



Initiate a pending host migration that has been scheduled by Linode or initiate a cross data center (DC) migration

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-migrate-linode-instance

## Samples

```shell
linode-cli linodes migrate 123 \ --region us-central \ --placement_group.id 528
```





## Arguments

* `--placement_group.id` - The placement group's ID. You need to provide it for all operations impacting it.

* `--region` - The region to which the Linode will be migrated. Must be a valid region slug. A list of regions can be viewed by running the [List regions](https://techdocs.akamai.com/linode-api/reference/get-regions) operation. A cross data center migration will cancel a pending migration that has not yet been initiated. A cross data center migration will initiate a [italic deep_pink3 on grey15]linode[i]migrate[/]datacenter_create[/] event.

* `--type` - Type of migration used in moving to a new host or Linode type.

[italic deep_pink3 on grey15]warm[/]: the Linode will not power down until the migration is complete.
Warm migrations are not available for DC migrations.

[italic deep_pink3 on grey15]cold[/]: the Linode will be powered down and migrated. When the migration
is complete, the Linode will be powered on.

* `--upgrade` - When initiating a cross DC migration, setting this value to true will also ensure that the Linode is upgraded to the latest generation of hardware that corresponds to your Linode's Type, if any free upgrades are available for it. If no free upgrades are available, and this value is set to true, then the endpoint will return a 400 error code and the migration will not be performed. If the data center set in the [italic deep_pink3 on grey15]region[/] field does not allow upgrades, then the endpoint will return a 400 error code and the migration will not be performed.



