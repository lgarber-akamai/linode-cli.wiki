# linode-cli databases postgresql-backup-snapshot (Create a managed PostgreSQL database backup snapshot)



__This operation is currently only available for customers who already have an active Managed Database

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-databases-postgre-sql-instance-backup

## Samples

```shell
linode-cli databases postgresql-backup-snapshot 123 \
  --label snapshot1 \
  --target primary
```





## Arguments

* `--label` - The label for the Database snapshot backup.

- Can only contain ASCII letters, numbers, and underscores ([italic deep_pink3 on grey15]_[/]).
- Must be unique among other backup labels for this Database.

* `--target` - The Database cluster target. If the Database is a high availability cluster, choosing [italic deep_pink3 on grey15]secondary[/] creates a snapshot backup of a replica node.



