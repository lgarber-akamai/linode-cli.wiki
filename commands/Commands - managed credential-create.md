# linode-cli managed credential-create (Create a managed credential)



Creates a Managed Credential

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-managed-credential

## Samples

```shell
linode-cli managed credential-create \
  --label prod-password-1 \
  --username johndoe \
  --password s3cur3P@ssw0rd
```





## Arguments

* `--id` - [b]Read-only[/] This Credential's unique ID.

* `--label` - The unique label for this Credential. This is for display purposes only.

* `--last_decrypted` - [b]Read-only[/] The date this Credential was last decrypted by a member of Linode special forces.

* `--password` - The password to use when accessing the Managed Service.

* `--username` - The username to use when accessing the Managed Service.



