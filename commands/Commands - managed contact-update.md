# linode-cli managed contact-update (Update a managed contact)



Updates information about a Managed Contact

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-managed-contact

## Samples

```shell
linode-cli managed contact-update 567 \
  --name "John Doe" \
  --email "john.doe@example.org" \
  --phone.primary "123-456-7890"
```





## Arguments

* `--email` - The address to email this Contact to alert them of issues.

* `--group` - [b]Filterable[/] A grouping for this Contact. This is for display purposes only.

* `--id` - [b]Read-only[/] This Contact's unique ID.

* `--name` - The name of this Contact.

* `--phone.primary` - This Contact's primary phone number.

* `--phone.secondary` - This Contact's secondary phone number.

* `--updated` - [b]Read-only[/] When this Contact was last updated.



