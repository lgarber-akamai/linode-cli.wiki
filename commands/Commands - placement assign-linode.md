# linode-cli placement assign-linode (Assign a placement group)



Add one or more compute instances to your placement group

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-group-add-linode

## Samples

```shell
linode-cli placement assignLinode 528 \
  --linodes 123 456 \
  --non-compliant true
```





## Arguments

* `--linodes` - The [italic deep_pink3 on grey15]linodeId[/] values for individual compute instances included in the placement group.



