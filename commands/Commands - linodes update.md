# linode-cli linodes update (Update a Linode)



Updates a Linode that you have permission to `read_write`

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-linode-instance

## Samples

```shell
linode-cli linodes update 7833080 \
  --label linode123 \
  --backups.schedule.day "Saturday" \
  --backups.schedule.window "W22" \
  --alerts.cpu 180 \
  --alerts.network_in 10 \
  --alerts.network_out 10 \
  --alerts.transfer_quota 80 \
  --alerts.io 10000
```





## Arguments

* `--alerts.cpu` - The percentage of CPU usage required to trigger an alert. If the average CPU usage over two hours exceeds this value, we'll send you an alert. Your Linode's total CPU capacity is represented as 100%, multiplied by its number of cores.

For example, a two core Linode's CPU capacity is represented as 200%. If you want to be alerted at 90% of a two core Linode's CPU capacity, set the alert value to [italic deep_pink3 on grey15]180[/].

The default value is 90% multiplied by the number of cores.

If the value is set to [italic deep_pink3 on grey15]0[/] (zero), the alert is disabled.

* `--alerts.io` - The amount of disk IO operation per second required to trigger an alert. If the average disk IO over two hours exceeds this value, we'll send you an alert. If set to [italic deep_pink3 on grey15]0[/] (zero), this alert is disabled.

* `--alerts.network_in` - The amount of incoming traffic, in Mbit/s, required to trigger an alert. If the average incoming traffic over two hours exceeds this value, we'll send you an alert. If this is set to [italic deep_pink3 on grey15]0[/] (zero), the alert is disabled.

* `--alerts.network_out` - The amount of outbound traffic, in Mbit/s, required to trigger an alert. If the average outbound traffic over two hours exceeds this value, we'll send you an alert. If this is set to [italic deep_pink3 on grey15]0[/] (zero), the alert is disabled.

* `--alerts.transfer_quota` - The percentage of network transfer that may be used before an alert is triggered. When this value is exceeded, we'll alert you. If this is set to [italic deep_pink3 on grey15]0[/] (zero), the alert is disabled.

* `--backups.available` - [b]Read-only[/] Whether Backups for this Linode are available for restoration.

Backups undergoing maintenance are not available for restoration.

* `--backups.enabled` - [b]Read-only[/] If this Linode has the Backup service enabled. To enable backups, run [Enable backups](https://techdocs.akamai.com/linode-api/reference/post-enable-backups).

* `--backups.last_successful` - [b]Read-only[/] The last successful backup date. 'null' if there was no previous backup.

* `--backups.schedule.day` - The day of the week that your Linode's weekly Backup is taken. If not set manually, a day will be chosen for you. Backups are taken every day, but backups taken on this day are preferred when selecting backups to retain for a longer period.

If not set manually, then when backups are initially enabled, this may come back as [italic deep_pink3 on grey15]Scheduling[/] until the [italic deep_pink3 on grey15]day[/] is automatically selected.

* `--backups.schedule.window` - The window in which your backups will be taken, in UTC. A backups window is a two-hour span of time in which the backup may occur.

For example, [italic deep_pink3 on grey15]W10[/] indicates that your backups should be taken between 10:00 and 12:00. If you do not choose a backup window, one will be selected for you automatically.

If not set manually, when backups are initially enabled this may come back as [italic deep_pink3 on grey15]Scheduling[/] until the [italic deep_pink3 on grey15]window[/] is automatically selected.

* `--created` - [b]Read-only[/] When this Linode was created.

* `--group` - [b]Filterable[/] A deprecated property denoting a group label for this Linode.

* `--has_user_data` - [b]Read-only[/] Whether this compute instance was provisioned utilizing [italic deep_pink3 on grey15]user_data[/] provided via the Metadata service. See the [Create a Linode](https://techdocs.akamai.com/linode-api/reference/post-linode-instance) description for more information on Metadata.

* `--host_uuid` - [b]Read-only[/] The Linode's host machine, as a UUID.

* `--hypervisor` - [b]Read-only[/] The virtualization software powering this Linode.

* `--id` - [b]Filterable[/], [b]Read-only[/] This Linode's ID which must be provided for all operations impacting this Linode.

* `--image` - An Image ID to deploy the Linode Disk from.

Run the [List images](https://techdocs.akamai.com/linode-api/reference/get-images) operation with authentication to view all available Images. Official Linode Images start with [italic deep_pink3 on grey15]linode/[/], while your Account's Images start with [italic deep_pink3 on grey15]private/[/]. Creating a disk from a Private Image requires [italic deep_pink3 on grey15]read_only[/] or [italic deep_pink3 on grey15]read_write[/] permissions for that Image. Run the [Update a user's grants](https://techdocs.akamai.com/linode-api/reference/put-user-grants) operation to adjust permissions for an Account Image.

* `--ipv4` - [b]Filterable[/], [b]Read-only[/] This Linode's IPv4 Addresses. Each Linode is assigned a single public IPv4 address upon creation, and may get a single private IPv4 address if needed. You may need to [Open a support ticket](https://techdocs.akamai.com/linode-api/reference/post-ticket) to get additional IPv4 addresses.

IPv4 addresses may be reassigned between your Linodes, or shared with other Linodes. See the [networking](https://techdocs.akamai.com/linode-api/reference/post-firewalls) operations for details.

* `--ipv6` - [b]Read-only[/] This Linode's IPv6 SLAAC address. This address is specific to a Linode, and may not be shared. If the Linode has not been assigned an IPv6 address, the return value will be [italic deep_pink3 on grey15]null[/].

* `--label` - [b]Filterable[/] The Linode's label is for display purposes only. If no label is provided for a Linode, a default will be assigned.

Linode labels have the following constraints:

- Must begin and end with an alphanumeric character.
- May only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]) or periods ([italic deep_pink3 on grey15].[/]).
- Cannot have two hyphens ([italic deep_pink3 on grey15]--[/]), underscores ([italic deep_pink3 on grey15]__[/]) or periods ([italic deep_pink3 on grey15]..[/]) in a row.

* `--placement_group` - [b]Read-only[/] Details on the [placement group](https://www.linode.com/docs/products/compute/compute-instances/guides/placement-groups/) that this Linode belongs to. Empty if the Linode isn't in a placement group.

* `--region` - [b]Filterable[/], [b]Read-only[/] This is the [region](https://techdocs.akamai.com/linode-api/reference/get-regions) where the Linode was deployed. A Linode's region can only be changed by initiating a [cross data center migration](https://techdocs.akamai.com/linode-api/reference/post-migrate-linode-instance).

* `--specs` - [b]Read-only[/] Information about the resources available to this Linode.

* `--status` - [b]Read-only[/] A brief description of this Linode's current state. This field may change without direct action from you. For example, when a Linode goes into maintenance mode its status will display [italic deep_pink3 on grey15]stopped[/].

* `--tags` - [b]Filterable[/] An array of tags applied to this object.  Tags are for organizational purposes only.

* `--type` - [b]Read-only[/] This is the [Linode type](https://techdocs.akamai.com/linode-api/reference/get-linode-types) that this Linode was deployed with. To change a Linode's Type, use [Resize a Linode](https://techdocs.akamai.com/linode-api/reference/post-resize-linode-instance).

* `--updated` - [b]Read-only[/] When this Linode was last updated.

* `--watchdog_enabled` - The watchdog, named Lassie, is a Shutdown Watchdog that monitors your Linode and will reboot it if it powers off unexpectedly. It works by issuing a boot job when your Linode powers off without a shutdown job being responsible. To prevent a loop, Lassie will give up if there have been more than 5 boot jobs issued within 15 minutes.



