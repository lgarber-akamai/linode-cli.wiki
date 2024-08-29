# linode-cli longview update (Update a Longview client)



Updates a Longview Client

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-longview-client

## Samples

```shell
linode-cli longview update 789 \
  --label client789
```





## Arguments

* `--api_key` - [b]Read-only[/] The API key for this Client, used when configuring the Longview Client application on your Linode.

Returns as [italic deep_pink3 on grey15][REDACTED][/] if you do not have read-write access to this client.

* `--apps` - [b]Read-only[/] The apps this Client is monitoring on your Linode. This is configured when you install the Longview Client application, and is present here for information purposes only.

* `--created` - [b]Read-only[/] When this Longview Client was created.

* `--id` - [b]Read-only[/] This Client's unique ID.

* `--install_code` - [b]Read-only[/] The install code for this Client, used when configuring the Longview Client application on your Linode.

Returns as [italic deep_pink3 on grey15][REDACTED][/] if you do not have read-write access to this client.

* `--label` - [b]Filterable[/] This Client's unique label. This is for display purposes only.

* `--updated` - [b]Read-only[/] When this Longview Client was last updated.



