# linode-cli nodebalancers update (Update a NodeBalancer)



Updates information about a NodeBalancer you can access

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-node-balancer

## Samples

```shell
linode-cli nodebalancers update 12345 \
  --label balancer12345 \
  --client_conn_throttle 0
```





## Arguments

* `--client_conn_throttle` - Throttle connections per second.  Set to 0 (zero) to disable throttling.

* `--created` - [b]Read-only[/] When this NodeBalancer was created.

* `--hostname` - [b]Read-only[/] This NodeBalancer's hostname, beginning with its IP address and ending with [i].ip.linodeusercontent.com[/].

* `--id` - [b]Read-only[/] This NodeBalancer's unique ID.

* `--ipv4` - [b]Filterable[/], [b]Read-only[/] This NodeBalancer's public IPv4 address.

* `--ipv6` - [b]Read-only[/] This NodeBalancer's public IPv6 address.

* `--label` - [b]Filterable[/] This NodeBalancer's label. These must be unique on your Account.

* `--region` - [b]Filterable[/], [b]Read-only[/] The Region where this NodeBalancer is located. NodeBalancers only support backends in the same Region.

* `--tags` - [b]Filterable[/] An array of Tags applied to this object.  Tags are for organizational purposes only.

* `--transfer` - [b]Read-only[/] Information about the amount of transfer this NodeBalancer has had so far this month.

* `--updated` - [b]Read-only[/] When this NodeBalancer was last updated.



