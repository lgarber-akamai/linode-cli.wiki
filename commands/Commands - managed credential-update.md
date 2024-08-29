# linode-cli managed credential-update (Update a managed credential)



Updates the label of a Managed Credential

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-managed-credential

## Samples

```shell
linode-cli managed credential-update 9991 \
  --label prod-password-1
```





## Arguments

* `--id` - [b]Read-only[/] This Credential's unique ID.

* `--label` - The unique label for this Credential. This is for display purposes only.

* `--last_decrypted` - [b]Read-only[/] The date this Credential was last decrypted by a member of Linode special forces.



