# linode-cli lke pool-update (Update a node pool)



Updates a node pool's count, labels and taints, and autoscaler configuration

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-lke-node-pool

## Samples

```shell
linode-cli lke pool-update 12345 456 \
  --count 6 \
  --autoscaler.enabled true \
  --autoscaler.max 12 \
  --autoscaler.min 3
```





## Arguments

* `--autoscaler.enabled` - Whether autoscaling is enabled for this Node Pool. Defaults to [italic deep_pink3 on grey15]false[/].

* `--autoscaler.max` - The maximum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/]. Defaults to the value provided by the [italic deep_pink3 on grey15]count[/] field.

* `--autoscaler.min` - The minimum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/].

* `--count` - The number of nodes in the Node Pool.

* `--labels.key` - The Kubernetes label key.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/])

* If the key begins with a DNS subdomain prefix and a single ([italic deep_pink3 on grey15]/[/]), like 'example.com/my-app', the maximum total length of the label key is 128 characters. Domain labels can be upto 62 characters after the '/'. The prefix part must adhere to RFC 1123 DNS subdomain restrictions.

* If the key does not begin with a DNS subdomain prefix, the maximum key length is 63 characters.

* `--labels.value` - The Kubernetes label value.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/]).

* May be specified as an empty string value with [italic deep_pink3 on grey15]""[/].

* `--taints` - Kubernetes taints to add to node pool nodes. Taints help control how pods are scheduled onto nodes, specifically allowing them to repel certain pods. To learn more, review [Add Labels and Taints to your LKE Node Pools](https://www.linode.com/docs/products/compute/kubernetes/guides/deploy-and-manage-cluster-with-the-linode-api/#add-labels-and-taints-to-your-lke-node-pools).

Specifying an empty array ([italic deep_pink3 on grey15][][/]) removes all previously set taints.



