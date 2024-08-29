# linode-cli managed service-update (Update a managed service)



Updates information about a Managed Service

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-managed-service

## Samples

```shell
linode-cli managed service-update 9994 \
  --service_type url \
  --label prod-1 \
  --address "https://example.org" \
  --timeout 30 \
  --body "it worked" \
  --consultation_group on-call \
  --notes "The service name is my-cool-application" \
  --credentials 9991
```





## Arguments

* `--address` - The URL at which this Service is monitored. URL parameters such as [italic deep_pink3 on grey15]?no-cache=1[/] are preserved. URL fragments/anchors such as [italic deep_pink3 on grey15]#monitor[/] are [b]not[/] preserved.

* `--body` - What to expect to find in the response body for the Service to be considered up.

* `--consultation_group` - The group of ManagedContacts who should be notified or consulted with when an Issue is detected.

* `--created` - [b]Read-only[/] When this Managed Service was created.

* `--credentials` - An array of ManagedCredential IDs that should be used when attempting to resolve issues with this Service.

* `--id` - [b]Read-only[/] This Service's unique ID.

* `--label` - The label for this Service. This is for display purposes only.

* `--notes` - Any information relevant to the Service that Linode special forces should know when attempting to resolve Issues.

* `--region` - The Region in which this Service is located. This is required if address is a private IP, and may not be set otherwise.

* `--service_type` - How this Service is monitored.

* `--status` - [b]Read-only[/] The current status of this Service.

* `--timeout` - How long to wait, in seconds, for a response before considering the Service to be down.

* `--updated` - [b]Read-only[/] When this Managed Service was last updated.



