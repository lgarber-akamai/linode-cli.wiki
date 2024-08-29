# linode-cli linodes reboot (Reboot a Linode)



Reboots a Linode you have permission to modify

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-reboot-linode-instance

## Samples

```shell
linode-cli linodes reboot 123
```





## Arguments

* `--config_id` - The Linode Config ID to reboot into.  If null or omitted, the last booted config will be used.  If there was no last booted config and this Linode only has one config, it will be used.  If a config cannot be determined, an error will be returned.



