# linode-cli linodes backup-restore (Restore a backup)



Restores a Linode's Backup to the specified Linode

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-restore-backup

## Samples

```shell
linode-cli linodes backup-restore 123 123456 \
  --linode_id 234 \
  --overwrite true
```





## Arguments

* `--linode_id` - The ID of the Linode to restore a Backup to.

* `--overwrite` - If True, deletes all Disks and Configs on the target Linode before restoring.

If False, and the Disk image size is larger than the available
space on the Linode, an error message indicating insufficient
space is returned.



