# linode-cli sshkeys create (Add an SSH key)



Adds an SSH Key to your Account profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-add-ssh-key

## Samples

```shell
linode-cli sshkeys create \
  --label "My SSH Key" \
  --ssh_key "ssh-rsa AAAA_valid_public_ssh_key_123456785== user@their-computer"
```





## Arguments

* `--created` - [b]Read-only[/] The date this key was added.

* `--id` - [b]Read-only[/] The unique identifier of an SSH Key object.

* `--label` - A label for the SSH Key.

* `--ssh_key` - The public SSH Key, which is used to authenticate to the root user of the Linodes you deploy.

Accepted formats:

- ssh-dss
- ssh-rsa
- ecdsa-sha2-nistp
- ssh-ed25519
- sk-ecdsa-sha2-nistp256 (Akamai-specific)



