# linode-cli linodes disk-reset-password (Reset a disk root password)



Resets the password of a Disk you have permission to `read_write`

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-reset-disk-password

## Samples

```shell
linode-cli linodes disk-reset-password \
  123 25674 \
  --password aComplex@Password
```





## Arguments

* `--password` - The new root password for the OS installed on this Disk. The password must meet the complexity strength validation requirements for a strong password.



