# linode-cli lke cluster-create (Create a Kubernetes cluster)



Creates a Kubernetes cluster

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-lke-cluster

## Samples

```shell
linode-cli lke cluster-create \
  --label cluster12345 \
  --region us-central \
  --k8s_version 1.27 \
  --control_plane.high_availability true \
  --node_pools.type g6-standard-4 --node_pools.count 6 \
  --node_pools.type g6-standard-8 --node_pools.count 3 \
  --node_pools.autoscaler.enabled true \
  --node_pools.autoscaler.max 12 \
  --node_pools.autoscaler.min 3 \
  --tags ecomm
```





## Arguments

* `--control_plane.high_availability` - Defines whether High Availability is enabled for the Control Plane Components of the cluster. Defaults to [italic deep_pink3 on grey15]false[/].

* `--k8s_version` - [b]Filterable[/] The desired Kubernetes version for this Kubernetes cluster in the format of <major>.<minor>, and the latest supported patch version will be deployed.

* `--label` - [b]Filterable[/] This Kubernetes cluster's unique label for display purposes only. Labels have the following constraints:

  - UTF-8 characters will be returned by the API using escape sequences of their Unicode code points. For example, the Japanese character [i]か[/] is 3 bytes in UTF-8 ([italic deep_pink3 on grey15]0xE382AB[/]). Its Unicode code point is 2 bytes ([italic deep_pink3 on grey15]0x30AB[/]). APIv4 supports this character and the API will return it as the escape sequence using six 1 byte characters which represent 2 bytes of Unicode code point ([italic deep_pink3 on grey15]"\u30ab"[/]).

  - 4 byte UTF-8 characters are not supported.

  - If the label is entirely composed of UTF-8 characters, the API response will return the code points using up to 193 1 byte characters.

* `--node_pools` - Specifies a collection of Linodes which will be members of a Kubernetes cluster.

  * `--node_pools.autoscaler.enabled` - Whether autoscaling is enabled for this Node Pool. Defaults to [italic deep_pink3 on grey15]false[/].

  * `--node_pools.autoscaler.max` - The maximum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/]. Defaults to the value provided by the [italic deep_pink3 on grey15]count[/] field.

  * `--node_pools.autoscaler.min` - The minimum number of nodes to autoscale to. Defaults to the Node Pool's [italic deep_pink3 on grey15]count[/].

  * `--node_pools.count` - The number of nodes in the Node Pool.

  * `--node_pools.disks` - [b]Note[/]. This field should be omitted except for special use cases. The disks specified here are partitions in [i]addition[/] to the primary partition and reduce the size of the primary partition, which can lead to stability problems for the Node.

This Node Pool's custom disk layout. Each item in this array will create a new disk partition for each node in this Node Pool.

  - The custom disk layout is applied to each node in this Node Pool.
  - The maximum number of custom disk partitions that can be configured is 7.
  - Once the requested disk partitions are allocated, the remaining disk space is allocated to the node's boot disk.
  - A Node Pool's custom disk layout is immutable over the lifetime of the Node Pool.

  * `--node_pools.labels.key` - The Kubernetes label key.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/])

* If the key begins with a DNS subdomain prefix and a single ([italic deep_pink3 on grey15]/[/]), like 'example.com/my-app', the maximum total length of the label key is 128 characters. Domain labels can be upto 62 characters after the '/'. The prefix part must adhere to RFC 1123 DNS subdomain restrictions.

* If the key does not begin with a DNS subdomain prefix, the maximum key length is 63 characters.

  * `--node_pools.labels.value` - The Kubernetes label value.

* This needs to begin and end with alphanumeric characters.

* May only consist of alphanumeric characters, dashes ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or dots ([italic deep_pink3 on grey15].[/]).

* May be specified as an empty string value with [italic deep_pink3 on grey15]""[/].

  * `--node_pools.tags` - [b]Filterable[/] An array of tags applied to this object. Tags are for organizational purposes only.

  * `--node_pools.taints` - Kubernetes taints to add to node pool nodes. Taints help control how pods are scheduled onto nodes, specifically allowing them to repel certain pods. To learn more, review [Add Labels and Taints to your LKE Node Pools](https://www.linode.com/docs/products/compute/kubernetes/guides/deploy-and-manage-cluster-with-the-linode-api/#add-labels-and-taints-to-your-lke-node-pools).

Specifying an empty array ([italic deep_pink3 on grey15][][/]) removes all previously set taints.

  * `--node_pools.type` - The Linode Type for all of the nodes in the Node Pool.

* `--region` - [b]Filterable[/] This Kubernetes cluster's location.

* `--tags` - [b]Filterable[/] An array of tags applied to the Kubernetes cluster. Tags are for organizational purposes only.



