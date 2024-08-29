# linode-cli nodebalancers node-create (Create a node)



Creates a NodeBalancer Node, a backend that can accept traffic for this NodeBalancer Config

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-node-balancer-node

## Samples

```shell
linode-cli nodebalancers node-create \
  12345 4567 \
  --address 192.168.210.120:80 \
  --label node54321 \
  --weight 50 \
  --mode accept
```





## Arguments

* `--address` - The private IP Address where this backend can be reached. This [i]must[/] be a private IP address.

* `--config_id` - [b]Read-only[/] The NodeBalancer Config ID that this Node belongs to.

* `--id` - [b]Read-only[/] This node's unique ID.

* `--label` - The label for this node.  This is for display purposes only.

* `--mode` - The mode this NodeBalancer should use when sending traffic to this backend.

- If set to [italic deep_pink3 on grey15]accept[/] this backend is accepting traffic.
- If set to [italic deep_pink3 on grey15]reject[/] this backend will not receive traffic.
- If set to [italic deep_pink3 on grey15]drain[/] this backend will not receive [i]new[/] traffic, but connections already pinned to it will continue to be routed to it.
- If set to [italic deep_pink3 on grey15]backup[/], this backend will only receive traffic if all [italic deep_pink3 on grey15]accept[/] nodes are down.

* `--nodebalancer_id` - [b]Read-only[/] The NodeBalancer ID that this Node belongs to.

* `--status` - [b]Read-only[/] The current status of this node, based on the configured checks of its NodeBalancer Config.

* `--weight` - Used when picking a backend to serve a request and is not pinned to a single backend yet.  Nodes with a higher weight will receive more traffic.



