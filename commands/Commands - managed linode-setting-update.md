# linode-cli managed linode-setting-update (Update a Linode's managed settings)



Updates a single Linode's Managed settings

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-managed-linode-setting

## Samples

```shell
linode-cli managed linode-setting-update \
  7833234 \
  --ssh.access true \
  --ssh.user linode \
  --ssh.port 22 \
  --ssh.ip 203.0.113.1
```





## Arguments

* `--group` - [b]Read-only[/] The group of the Linode these Settings are for. This is for display purposes only.

* `--id` - [b]Read-only[/] The ID of the Linode these Settings are for.

* `--label` - [b]Read-only[/] The label of the Linode these Settings are for.

* `--ssh.access` - If true, Linode special forces may access this Linode over ssh to respond to Issues.

* `--ssh.ip` - The IP Linode special forces should use to access this Linode when responding to an Issue.

By default, any of a Linode's IP addresses can be used for incident response access.

* `--ssh.port` - The port Linode special forces should use to access this Linode over ssh to respond to an Issue.

The default [italic deep_pink3 on grey15]null[/] value corresponds to port 22.

* `--ssh.user` - The specific user, if any, Linode's special forces should use when accessing this Linode to respond to an issue.

The default [italic deep_pink3 on grey15]null[/] value corresponds to the root user.



