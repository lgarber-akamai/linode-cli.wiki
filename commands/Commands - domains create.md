# linode-cli domains create (Create a domain)



Adds a new Domain to Linode's DNS Manager

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-domain

## Samples

```shell
linode-cli domains create \
  --type master \
  --domain example.org \
  --soa_email admin@example.org
```





## Arguments

* `--axfr_ips` - The list of IPs that may perform a zone transfer for this Domain. The total combined length of all data within this array cannot exceed 1000 characters.

[b]Note[/]. This is potentially dangerous, and should be set to an empty list unless you intend to use it.

* `--description` - A description for this Domain. This is for display purposes only.

* `--domain` - [b]Filterable[/] The domain this Domain represents. Domain labels cannot be longer than 63 characters and must conform to [RFC1035](https://tools.ietf.org/html/rfc1035). Domains must be unique on Linode's platform, including across different Linode accounts; there cannot be two Domains representing the same domain.

* `--expire_sec` - The amount of time in seconds that may pass before this Domain is no longer authoritative.

- Valid values are 0, 30, 120, 300, 3600, 7200, 14400, 28800, 57600, 86400, 172800, 345600, 604800, 1209600, and 2419200.

- Any other value is rounded up to the nearest valid value.

- A value of 0 is equivalent to the default value of 1209600.

* `--group` - [b]Filterable[/] The group this Domain belongs to.  This is for display purposes only.

* `--id` - [b]Read-only[/] This Domain's unique ID.

* `--master_ips` - The IP addresses representing the master DNS for this Domain. At least one value is required for [italic deep_pink3 on grey15]type[/] slave Domains. The total combined length of all data within this array cannot exceed 1000 characters.

* `--refresh_sec` - The amount of time in seconds before this Domain should be refreshed.

- Valid values are 0, 30, 120, 300, 3600, 7200, 14400, 28800, 57600, 86400, 172800, 345600, 604800, 1209600, and 2419200.

- Any other value is rounded up to the nearest valid value.

- A value of 0 is equivalent to the default value of 14400.

* `--retry_sec` - The interval, in seconds, at which a failed refresh should be retried.

- Valid values are 0, 30, 120, 300, 3600, 7200, 14400, 28800, 57600, 86400, 172800, 345600, 604800, 1209600, and 2419200.

- Any other value is rounded up to the nearest valid value.

- A value of 0 is equivalent to the default value of 14400.

* `--soa_email` - Start of Authority email address. This is required for [italic deep_pink3 on grey15]type[/] master Domains.

* `--status` - Used to control whether this Domain is currently being rendered.

* `--tags` - [b]Filterable[/] An array of tags applied to this object.  Tags are for organizational purposes only.

* `--ttl_sec` - "Time to Live" - the amount of time in seconds that this Domain's records may be cached by resolvers or other domain servers.

- Valid values are 0, 30, 120, 300, 3600, 7200, 14400, 28800, 57600, 86400, 172800, 345600, 604800, 1209600, and 2419200.
- Any other value is rounded up to the nearest valid value.
- A value of 0 is equivalent to the default value of 86400.

* `--type` - Whether this Domain represents the authoritative source of information for the domain it describes ([italic deep_pink3 on grey15]master[/]), or whether it is a read-only copy of a master ([italic deep_pink3 on grey15]slave[/]).



