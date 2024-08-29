# linode-cli databases postgresql-create (Create a managed PostgreSQL database)



__This operation is currently only available for customers who already have an active Managed Database

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-databases-postgre-sql-instances

## Samples

```shell
linode-cli databases postgresql-create \
  --label example-db \
  --region us-east \
  --type g6-dedicated-2 \
  --cluster_size 3 \
  --engine postgresql/13.2 \
  --encrypted false \
  --ssl_connection false \
  --replication_type asynch \
  --replication_commit_type local \
  --allow_list 203.0.113.1 \
  --allow_list 192.0.1.0/24
```





## Arguments

* `--allow_list` - A list of IP addresses that can access the Managed Database. Each item can be a single IP address or a range in CIDR format.

By default, this is an empty array ([italic deep_pink3 on grey15][][/]), which blocks all connections (both public and private) to the Managed Database.

If [italic deep_pink3 on grey15]0.0.0.0/0[/] is a value in this list, then all IP addresses can access the Managed Database.

* `--cluster_size` - The number of Linode Instance nodes deployed to the Managed Database.

Choosing 3 nodes creates a high availability cluster consisting of 1 primary node and 2 replica nodes.

* `--encrypted` - Whether the Managed Databases is encrypted.

* `--engine` - The Managed Database engine in engine/version format.

* `--label` - [b]Filterable[/] A unique, user-defined string referring to the Managed Database.

* `--region` - [b]Filterable[/] The [Region](https://techdocs.akamai.com/linode-api/reference/get-regions) ID for the Managed Database.

* `--replication_commit_type` - The synchronization level of the replicating server.

Must be [italic deep_pink3 on grey15]local[/] or [italic deep_pink3 on grey15]off[/] for the [italic deep_pink3 on grey15]asynch[/] replication type.

* `--replication_type` - The replication method used for the Managed Database.

Defaults to [italic deep_pink3 on grey15]none[/] for a single cluster and [italic deep_pink3 on grey15]asynch[/] for a high availability cluster.

Must be [italic deep_pink3 on grey15]none[/] for a single node cluster.

Must be [italic deep_pink3 on grey15]asynch[/] for a high availability cluster.

* `--ssl_connection` - Whether to require SSL credentials to establish a connection to the Managed Database.

Run the [Get managed PostgreSQL database credentials](https://techdocs.akamai.com/linode-api/reference/get-databases-postgre-sql-instance-credentials) operation for access information.

* `--type` - [b]Filterable[/] The Linode Instance type used by the Managed Database for its nodes.



