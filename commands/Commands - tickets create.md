# linode-cli tickets create (Open a support ticket)



Open a Support Ticket

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-ticket

## Samples

```shell
linode-cli tickets create \
  --description "I'm having trouble setting the root password on my Linode. I tried following the instructions but something is not working and I'm not sure what I'm doing wrong. Can you please help me figure out how I can reset it?" \
  --linode_id 123 \
  --summary "Having trouble resetting root password on my Linode"
```





## Arguments

* `--database_id` - The ID of the Managed Database this ticket is regarding, if relevant.

* `--description` - The full details of the issue or question.

* `--domain_id` - The ID of the Domain this ticket is regarding, if relevant.

* `--firewall_id` - The ID of the Firewall this ticket is regarding, if relevant.

* `--linode_id` - The ID of the Linode this ticket is regarding, if relevant.

* `--lkecluster_id` - The ID of the Kubernetes cluster this ticket is regarding, if relevant.

* `--longviewclient_id` - The ID of the Longview client this ticket is regarding, if relevant.

* `--managed_issue` - Designates if this ticket is related to a [Managed service](https://www.linode.com/products/managed/). If [italic deep_pink3 on grey15]true[/], the following constraints will apply:

- No ID attributes (i.e. [italic deep_pink3 on grey15]linode_id[/], [italic deep_pink3 on grey15]domain_id[/], etc.) should be provided with this request.
- Your account must have a managed service [enabled](https://techdocs.akamai.com/linode-api/reference/post-enable-managed-service).

* `--nodebalancer_id` - The ID of the NodeBalancer this ticket is regarding, if relevant.

* `--region` - The [Region](https://techdocs.akamai.com/linode-api/reference/get-regions) ID for the associated VLAN this ticket is regarding.

Only allowed when submitting a VLAN ticket.

* `--summary` - The summary or title for this SupportTicket.

* `--vlan` - The label of the VLAN this ticket is regarding, if relevant. To view your VLANs, run the [List VLANs](https://techdocs.akamai.com/linode-api/reference/get-vlans)) operation.

Requires a specified [italic deep_pink3 on grey15]region[/] to identify the VLAN.

* `--volume_id` - The ID of the Volume this ticket is regarding, if relevant.

* `--vpc_id` - The ID of the VPC this ticket is regarding, if relevant.



