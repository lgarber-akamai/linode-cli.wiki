# linode-cli profile token-create (Create a personal access token)



Creates a Personal Access Token for your User

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-personal-access-token

## Samples

```shell
linode-cli profile token-create \
  --scopes '*' \
  --expiry '2018-01-01T13:46:32' \
  --label linode-cli
```





## Arguments

* `--expiry` - When this token should be valid until.  If omitted, the new token will be valid until it is manually revoked.

* `--label` - [b]Filterable[/] This token's label.  This is for display purposes only, but can be used to more easily track what you're using each token for.

* `--scopes` - The access [scopes](https://techdocs.akamai.com/linode-api/reference/get-started#oauth-reference) to grant to the created token. These cannot be changed after creation, and may not exceed the scopes of the acting token.

If omitted or entered with a wildcard character ([italic deep_pink3 on grey15]*[/]), the new token will have the same scopes as the acting token.

Multiple scopes are separated by a space character ([italic deep_pink3 on grey15] [/]).

For example, [italic deep_pink3 on grey15]linodes:read_write account:read_only[/].



