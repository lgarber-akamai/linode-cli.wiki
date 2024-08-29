# linode-cli lke cluster-update (Update a Kubernetes cluster)



Updates a Kubernetes cluster

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-lke-cluster

## Samples

```shell
linode-cli lke cluster-update 12345 \
  --label lkecluster54321 \
  --control_plane.high_availability true \
  --k8s_version 1.27 \
  --tags ecomm \
  --tags blog \
  --tags prod \
  --tags monitoring
```





## Arguments

* `--control_plane.high_availability` - Defines whether High Availability is enabled for the Control Plane Components of the cluster. Defaults to [italic deep_pink3 on grey15]false[/].

* `--k8s_version` - The desired Kubernetes version for this Kubernetes cluster in the format of <major>.<minor>. New and recycled Nodes in this cluster will be installed with the latest available patch for the Cluster's Kubernetes version.

When upgrading the Kubernetes version, only the next latest minor version following the current version can be deployed. For example, a cluster with Kubernetes version 1.19 can be upgraded to version 1.20, but not directly to 1.21.

The Kubernetes version of a cluster can not be downgraded.

* `--label` - [b]Filterable[/] This Kubernetes cluster's unique label for display purposes only. Labels have the following constraints:

  - UTF-8 characters will be returned by the API using escape sequences of their Unicode code points. For example, the Japanese character [i]か[/] is 3 bytes in UTF-8 ([italic deep_pink3 on grey15]0xE382AB[/]). Its Unicode code point is 2 bytes ([italic deep_pink3 on grey15]0x30AB[/]). APIv4 supports this character and the API will return it as the escape sequence using six 1 byte characters which represent 2 bytes of Unicode code point ([italic deep_pink3 on grey15]"\u30ab"[/]).

  - 4 byte UTF-8 characters are not supported.

  - If the label is entirely composed of UTF-8 characters, the API response will return the code points using up to 193 1 byte characters.

* `--tags` - An array of tags applied to the Kubernetes cluster. Tags are for organizational purposes only. To delete a tag, exclude it from your [italic deep_pink3 on grey15]tags[/] array.



