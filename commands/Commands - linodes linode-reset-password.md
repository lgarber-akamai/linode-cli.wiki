# linode-cli linodes linode-reset-password (Reset a Linode's root password)



Resets the root password for this Linode

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-reset-linode-password

## Samples

```shell
linode-cli linodes linode-reset-password 123 a$eCure4assw0rd!43v51
```





## Arguments

* `--root_pass` - The root user's password on this Linode. Linode passwords must meet a password strength score requirement that is calculated internally by the API. If the strength requirement is not met, you will receive a Password does not meet strength requirement error.



