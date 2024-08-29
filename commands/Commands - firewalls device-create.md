# linode-cli firewalls device-create (Create a firewall device)



Creates a Firewall Device, which assigns a Firewall to a service (referred to as the Device's `entity`) and applies the Firewall's Rules to the device

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-firewall-device

## Samples

```shell
linode-cli firewalls device-create 123 \
  --id 456 \
  --type "linode"
```





## Arguments

* `--id` - The entity's ID.

* `--label` - [b]Read-only[/] The entity's label.

* `--type` - The entity's type.

* `--url` - [b]Read-only[/] The API URL path you can use to access this entity.



