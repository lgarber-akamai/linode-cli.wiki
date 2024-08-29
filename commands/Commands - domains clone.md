# linode-cli domains clone (Clone a domain)



Clones a Domain and all associated DNS records from a Domain that is registered in Linode's DNS manager

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-clone-domain

## Samples

```shell
linode-cli domains clone 123 --domain example.com
```





## Arguments

* `--domain` - [b]Filterable[/] The new domain for the clone. Domain labels cannot be longer than 63 characters and must conform to [RFC1035](https://tools.ietf.org/html/rfc1035). Domains must be unique on Linode's platform, including across different Linode accounts; there cannot be two Domains representing the same domain.



