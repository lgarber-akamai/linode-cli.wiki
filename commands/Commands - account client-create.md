# linode-cli account client-create (Create an OAuth client)



Creates an OAuth Client, which can be used to allow users (using their Linode account) to log in to your own application, and optionally grant your application some amount of access to their Linodes or other entities

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-client

## Samples

```shell
linode-cli account client-create \
  --label Test_Client_1 \
  --redirect_uri https://example.org/callback
```





## Arguments

* `--id` - [b]Read-only[/] The OAuth Client ID.  This is used to identify the client, and is a publicly-known value (it is not a secret).

* `--label` - [b]Filterable[/] The name of this application.  This will be presented to users when they are asked to grant it access to their Account.

* `--public` - [b]Filterable[/] If this is a public or private OAuth Client.  Public clients have a slightly different authentication workflow than private clients.  See the [OAuth spec](https://oauth.net/2/) for more details.

* `--redirect_uri` - The location a successful log in from [login.linode.com](https://login.linode.com) should be redirected to for this client.  The receiver of this redirect should be ready to accept an OAuth exchange code and finish the OAuth exchange.

* `--secret` - [b]Read-only[/] The OAuth Client secret, used in the OAuth exchange.  This is returned as [italic deep_pink3 on grey15]<REDACTED>[/] except when an OAuth Client is created or its secret is reset.  This is a secret, and should not be shared or disclosed publicly.

* `--status` - [b]Read-only[/] The status of this application.  [italic deep_pink3 on grey15]active[/] by default.

* `--thumbnail_url` - [b]Read-only[/] The URL where this client's thumbnail may be viewed, or [italic deep_pink3 on grey15]null[/] if this client does not have a thumbnail set.



