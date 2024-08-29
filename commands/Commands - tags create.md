# linode-cli tags create (Create a tag)



Creates a new Tag and optionally tags requested objects with it immediately

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-tag

## Samples

```shell
linode-cli tags create \
  --label 'example tag' \
  --linodes 123 \
  --linodes 456 \
  --volumes 9082 \
  --volumes 10003
```





## Arguments

* `--domains` - A list of Domain IDs to apply the new Tag to.  You must be allowed to [italic deep_pink3 on grey15]read_write[/] all of the requested Domains, or the Tag will not be created and an error will be returned.

* `--label` - The new Tag.

* `--linodes` - A list of Linode IDs to apply the new Tag to.  You must be allowed to [italic deep_pink3 on grey15]read_write[/] all of the requested Linodes, or the Tag will not be created and an error will be returned.

* `--nodebalancers` - A list of NodeBalancer IDs to apply the new Tag to. You must be allowed to [italic deep_pink3 on grey15]read_write[/] all of the requested NodeBalancers, or the Tag will not be created and an error will be returned.

* `--volumes` - A list of Volume IDs to apply the new Tag to.  You must be allowed to [italic deep_pink3 on grey15]read_write[/] all of the requested Volumes, or the Tag will not be created and an error will be returned.



