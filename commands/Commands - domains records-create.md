# linode-cli domains records-create (Create a domain record)



Adds a new Domain Record to the zonefile this Domain represents

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-domain-record

## Samples

```shell
linode-cli domains records-create 123 \
  --type A \
  --name test \
  --target 203.0.113.1 \
  --priority 50 \
  --weight 50 \
  --port 80 \
  --ttl_sec 604800
```





## Arguments

* `--created` - [b]Read-only[/] When this Domain Record was created.

* `--id` - [b]Read-only[/] This Record's unique ID.

* `--name` - [b]Filterable[/] The name of this Record. For requests, this property's actual usage and whether it is required depends on the type of record this represents:

[italic deep_pink3 on grey15]A[/] and [italic deep_pink3 on grey15]AAAA[/]: The hostname or FQDN of the Record.

[italic deep_pink3 on grey15]NS[/]: The subdomain, if any, to use with the Domain of the Record. Wildcard NS records ([italic deep_pink3 on grey15]*[/]) are not supported.

[italic deep_pink3 on grey15]MX[/]: The mail subdomain. For example, [italic deep_pink3 on grey15]sub[/] for the address [italic deep_pink3 on grey15]user@sub.example.com[/] under the [italic deep_pink3 on grey15]example.com[/] Domain.

- The left-most subdomain component may be an asterisk ([italic deep_pink3 on grey15]*[/]) to designate a wildcard subdomain.
- Other subdomain components must only contain letters, digits, and hyphens, start with a letter, end with a letter or digit, and contain less than 64 characters.
- Must be an empty string ([italic deep_pink3 on grey15]""[/]) for a Null MX Record.

[italic deep_pink3 on grey15]CNAME[/]: The hostname. Must be unique. Required.

[italic deep_pink3 on grey15]TXT[/]: The hostname.

[italic deep_pink3 on grey15]SRV[/]: Unused. Use the [italic deep_pink3 on grey15]service[/] property to set the service name for this record.

[italic deep_pink3 on grey15]CAA[/]: The subdomain. Omit or enter an empty string ([italic deep_pink3 on grey15]""[/]) to apply to the entire Domain.

[italic deep_pink3 on grey15]PTR[/]: See our guide on how to [Configure Your Linode for Reverse DNS
(rDNS)](https://www.linode.com/docs/guides/configure-rdns/).

* `--port` - The port this Record points to. Only valid and required for SRV record requests.

* `--priority` - The priority of the target host for this Record. Lower values are preferred. Only valid for MX and SRV record requests. Required for SRV record requests.

Defaults to [italic deep_pink3 on grey15]0[/] for MX record requests. Must be [italic deep_pink3 on grey15]0[/] for Null MX records.

* `--protocol` - The protocol this Record's service communicates with. An underscore ([italic deep_pink3 on grey15]_[/]) is prepended automatically to the submitted value for this property. Only valid for SRV record requests.

* `--service` - The name of the service. An underscore ([italic deep_pink3 on grey15]_[/]) is prepended and a period ([italic deep_pink3 on grey15].[/]) is appended automatically to the submitted value for this property. Only valid and required for SRV record requests.

* `--tag` - [b]Filterable[/] The tag portion of a CAA record. Only valid and required for CAA record requests.

* `--target` - [b]Filterable[/] The target for this Record. For requests, this property's actual usage and whether it is required depends on the type of record this represents:

[italic deep_pink3 on grey15]A[/] and [italic deep_pink3 on grey15]AAAA[/]: The IP address. Use [italic deep_pink3 on grey15][remote_addr][/] to submit the IPv4 address of the request. Required.

[italic deep_pink3 on grey15]NS[/]: The name server. Must be a valid domain. Required.

[italic deep_pink3 on grey15]MX[/]: The mail server. Must be a valid domain unless creating a Null MX Record. Required.

- Must have less than 254 total characters.
- The left-most domain component may be an asterisk ([italic deep_pink3 on grey15]*[/]) to designate a wildcard domain.
- Other domain components must only contain letters, digits, and hyphens, start with a letter, end with a letter or digit, and contain less than 64 characters.
- To create a [Null MX Record](https://datatracker.ietf.org/doc/html/rfc7505), first [remove](https://techdocs.akamai.com/linode-api/reference/delete-domain-record) any additional MX records, then create an MX record with empty strings ([italic deep_pink3 on grey15]""[/]) for the [italic deep_pink3 on grey15]target[/] and [italic deep_pink3 on grey15]name[/]. If a Domain has a Null MX record, new MX records cannot be created.

[italic deep_pink3 on grey15]CNAME[/]: The alias. Must be a valid domain. Required.

[italic deep_pink3 on grey15]TXT[/]: The value. Required.

[italic deep_pink3 on grey15]SRV[/]: The target domain or subdomain. If a subdomain is entered, it is automatically used with the Domain.
To configure for a different domain, enter a valid FQDN. For example, the value [italic deep_pink3 on grey15]www[/] with a Domain for
[italic deep_pink3 on grey15]example.com[/] results in a target set to [italic deep_pink3 on grey15]www.example.com[/], whereas the value [italic deep_pink3 on grey15]sample.com[/] results in a
target set to [italic deep_pink3 on grey15]sample.com[/]. Required.

[italic deep_pink3 on grey15]CAA[/]: The value. For [italic deep_pink3 on grey15]issue[/] or [italic deep_pink3 on grey15]issuewild[/] tags, the domain of your certificate issuer. For the [italic deep_pink3 on grey15]iodef[/]
tag, a contact or submission URL (domain, http, https, or mailto). Requirements depend on the tag for this record:

  - [italic deep_pink3 on grey15]issue[/]: The domain of your certificate issuer. Must include a valid domain. May include additional parameters separated with semicolons ([italic deep_pink3 on grey15];[/]), for example: [italic deep_pink3 on grey15]www.example.com; foo=bar[/]
  - [italic deep_pink3 on grey15]issuewild[/]: The domain of your wildcard certificate issuer. Must be a valid domain and must not start with an asterisk ([italic deep_pink3 on grey15]*[/]).
  - [italic deep_pink3 on grey15]iodef[/]: Must be either (1) a valid domain, (2) a valid domain prepended with [italic deep_pink3 on grey15]http://[/] or [italic deep_pink3 on grey15]https://[/], or (3) a valid email address prepended with [italic deep_pink3 on grey15]mailto:[/].

[italic deep_pink3 on grey15]PTR[/]: Required. See our guide on how to [Configure Your Linode for Reverse DNS
(rDNS)](https://www.linode.com/docs/guides/configure-rdns/).

With the exception of A, AAAA, and CAA records, this field accepts a trailing period.

* `--ttl_sec` - "Time to Live" - the amount of time in seconds that this Domain's records may be cached by resolvers or other domain servers. Valid values are 300, 3600, 7200, 14400, 28800, 57600, 86400, 172800, 345600, 604800, 1209600, and 2419200 - any other value will be rounded to the nearest valid value.

* `--type` - [b]Filterable[/] The type of Record this is in the DNS system. For example, A records associate a domain name with an IPv4 address, and AAAA records associate a domain name with an IPv6 address. For more information, see the guides on [DNS Record Types](https://www.linode.com/docs/products/networking/dns-manager/guides/#dns-record-types).

* `--updated` - [b]Read-only[/] When this Domain Record was last updated.

* `--weight` - The relative weight of this Record used in the case of identical priority. Higher values are preferred. Only valid and required for SRV record requests.



