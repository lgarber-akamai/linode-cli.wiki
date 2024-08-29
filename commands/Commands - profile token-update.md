# linode-cli profile token-update (Update a personal access token)



Updates a Personal Access Token

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-personal-access-token

## Samples

```shell
linode-cli profile token-update 123 \
  --label linode-cli
```





## Arguments

* `--created` - [b]Filterable[/], [b]Read-only[/] The date and time this token was created.

* `--expiry` - [b]Read-only[/] When this token will expire.  Personal Access Tokens cannot be renewed, so after this time the token will be completely unusable and a new token will need to be generated.  Tokens may be created with [italic deep_pink3 on grey15]null[/] as their expiry and will never expire unless revoked.

* `--id` - [b]Read-only[/] This token's unique ID, which can be used to revoke it.

* `--label` - [b]Filterable[/] This token's label.  This is for display purposes only, but can be used to more easily track what you're using each token for.

* `--scopes` - [b]Read-only[/] The scopes this token was created with. These define what parts of the Account the token can be used to access. Many command-line tools, such as the [Linode CLI](https://github.com/linode/linode-cli), require tokens with access to [italic deep_pink3 on grey15]*[/]. Tokens with more restrictive scopes are generally more secure.

* `--token` - [b]Read-only[/] The token used to access the API.  When the token is created, the full token is returned here.  Otherwise, only the first 16 characters are returned.



