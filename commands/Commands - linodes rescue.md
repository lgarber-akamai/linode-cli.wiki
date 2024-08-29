# linode-cli linodes rescue (Boot a Linode into rescue mode)



Rescue Mode is a safe environment for performing many system recovery and disk management tasks

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-rescue-linode-instance

## Samples

```shell
linode-cli linodes rescue 123 \
  --devices.sda.disk_id 124458
```





## Arguments

* `--devices.sda.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sda.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdb.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdb.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdc.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdc.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdd.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdd.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sde.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sde.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdf.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdf.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdg.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdg.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.



