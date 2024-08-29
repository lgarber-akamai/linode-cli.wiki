# linode-cli databases postgresql-update (Update a managed PostgreSQL database)



__This operation is currently only available for customers who already have an active Managed Database

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-databases-postgre-sql-instance

## Samples

```shell
linode-cli databases postgresql-update 123 \
  --label example-db \
  --allow_list 203.0.113.1 \
  --allow_list 192.0.1.0/24 \
  --type g6-standard-1 \
  --updates.frequency monthly \
  --updates.duration 3 \
  --updates.hour_of_day 12 \
  --updates.day_of_week 4 \
  --updates.week_of_month 3
```





## Arguments

* `--allow_list` - A list of IP addresses that can access the Managed Database. Each item can be a single IP address or a range in CIDR format.

By default, this is an empty array ([italic deep_pink3 on grey15][][/]), which blocks all connections (both public and private) to the Managed Database.

If [italic deep_pink3 on grey15]0.0.0.0/0[/] is a value in this list, then all IP addresses can access the Managed Database.

* `--label` - [b]Filterable[/] A unique, user-defined string referring to the Managed Database.

* `--type` - Request re-sizing of your cluster to a Linode Type with more disk space. For example, you could request a Linode Type that uses a higher plan.

- Needs to be a Linode Type with more disk space than your current Linode.

- Resizing to a larger Linode Type can accrue additional cost. Review the [italic deep_pink3 on grey15]price[/] output from the [List types](https://techdocs.akamai.com/linode-api/reference/get-linode-types) operation for more information.

- You can't update the [italic deep_pink3 on grey15]allow_list[/] and set a new [italic deep_pink3 on grey15]type[/] in the same request.

- Any active updates to your cluster need to complete before you can request a resize. The reverse is also true: An active resizing needs to complete before you can perform any other update.

* `--updates.day_of_week` - The day to perform maintenance. 1=Monday, 2=Tuesday, etc.

* `--updates.duration` - The maximum maintenance window time in hours.

* `--updates.frequency` - Whether maintenance occurs on a weekly or monthly basis.

* `--updates.hour_of_day` - The hour to begin maintenance based in UTC time.

* `--updates.week_of_month` - The week of the month to perform [italic deep_pink3 on grey15]monthly[/] frequency updates. Defaults to [italic deep_pink3 on grey15]null[/].

- Required for [italic deep_pink3 on grey15]monthly[/] frequency updates.

- Must be [italic deep_pink3 on grey15]null[/] for [italic deep_pink3 on grey15]weekly[/] frequency updates.



