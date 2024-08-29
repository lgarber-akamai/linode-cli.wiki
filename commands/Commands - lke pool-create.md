# linode-cli lke pool-create (Create a node pool)



Creates a new Node Pool for the designated Kubernetes cluster

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-lke-cluster-pools

## Samples

```shell
linode-cli lke pool-create 12345 \
  --type g6-standard-4 \
  --count 6 \
  --tags example-tag \
  --autoscaler.enabled true \
  --autoscaler.max 12 \
  --autoscaler.min 3
```





## Arguments

* `--autoscaler.enabled` - Whether autoscaling is enabled for this Node Pool. Defaults to [italic deep_pink3 on grey15]false[/].

* `--autoscaler.max` - The maximum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/]. Defaults to the value provided by the [italic deep_pink3 on grey15]count[/] field.

* `--autoscaler.min` - The minimum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/].

* `--count` - The number of nodes in the Node Pool.

* `--disks` - [b]Note[/]. This field should be omitted except for special use cases. The disks specified here are partitions in [i]addition[/] to the primary partition and reduce the size of the primary partition, which can lead to stability problems for the Node.

This Node Pool's custom disk layout. Each item in this array will create a new disk partition for each node in this Node Pool.

  - The custom disk layout is applied to each node in this Node Pool.
  - The maximum number of custom disk partitions that can be configured is 7.
  - Once the requested disk partitions are allocated, the remaining disk space is allocated to the node's boot disk.
  - A Node Pool's custom disk layout is immutable over the lifetime of the Node Pool.

* `--labels.key` - The Kubernetes label key.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/])

* If the key begins with a DNS subdomain prefix and a single ([italic deep_pink3 on grey15]/[/]), like 'example.com/my-app', the maximum total length of the label key is 128 characters. Domain labels can be upto 62 characters after the '/'. The prefix part must adhere to RFC 1123 DNS subdomain restrictions.

* If the key does not begin with a DNS subdomain prefix, the maximum key length is 63 characters.

* `--labels.value` - The Kubernetes label value.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/]).

* May be specified as an empty string value with [italic deep_pink3 on grey15]""[/].

* `--tags` - [b]Filterable[/] An array of tags applied to this object. Tags are for organizational purposes only.

* `--taints` - Kubernetes taints to add to node pool nodes. Taints help control how pods are scheduled onto nodes, specifically allowing them to repel certain pods. To learn more, review [Add Labels and Taints to your LKE Node Pools](https://www.linode.com/docs/products/compute/kubernetes/guides/deploy-and-manage-cluster-with-the-linode-api/#add-labels-and-taints-to-your-lke-node-pools).

Specifying an empty array ([italic deep_pink3 on grey15][][/]) removes all previously set taints.

* `--type` - The Linode Type for all of the nodes in the Node Pool.



