# linode-cli account settings-update (Update account settings)



Updates your account settings

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-account-settings

## Samples

```shell
linode-cli account settings-update \
  --network_helper false
```





## Arguments

* `--backups_enabled` - Account-wide backups default.  If [italic deep_pink3 on grey15]true[/], all Linodes created will automatically be enrolled in the Backups service.  If [italic deep_pink3 on grey15]false[/], Linodes will not be enrolled by default, but may still be enrolled on creation or later.

* `--longview_subscription` - [b]Read-only[/] The Longview Pro tier you are currently subscribed to. The value must be a [Longview subscription](https://techdocs.akamai.com/linode-api/reference/get-longview-subscriptions) ID or [italic deep_pink3 on grey15]null[/] for Longview Free.

* `--managed` - [b]Read-only[/] Our 24/7 incident response service. This robust, multi-homed monitoring system distributes monitoring checks to ensure that your servers remain online and available at all times. Linode Managed can monitor any service or software stack reachable over TCP or HTTP. Once you add a service to Linode Managed, we'll monitor it for connectivity, response, and total request time.

* `--network_helper` - Enables network helper across all users by default for new Linodes and Linode Configs.

* `--object_storage` - [b]Read-only[/] A string describing the status of this account's Object Storage service enrollment.



