# linode-cli lke regenerate (Regenerate a Kubernetes cluster)



Regenerate the Kubeconfig file and/or the service account token for a Cluster

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-lke-cluster-regenerate

## Samples

```shell
linode-cli lke regenerate 12345 \
    --kubeconfig true \
    --servicetoken true
```





## Arguments

* `--kubeconfig` - Whether to delete and regenerate the Kubeconfig file for this Cluster.

* `--servicetoken` - Whether to delete and regenerate the service access token for this Cluster.



