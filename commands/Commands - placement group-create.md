# linode-cli placement group-create (Create placement group)



Creates a placement group on your account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-placement-group

## Samples

```shell
linode-cli placement create \
  --label PG_Miami_failover \
  --region us-mia \
  --placement_group_type "anti-affinity:local" \
  --placement_group_policy strict
```





## Arguments

* `--label` - A unique name for the placement group. A placement group [italic deep_pink3 on grey15]label[/] has the following constraints:

- It needs to begin and end with an alphanumeric character.
- It can only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]), or periods ([italic deep_pink3 on grey15].[/]).

* `--placement_group_policy` - How requests to add future compute instances to your placement group are handled:

- [italic deep_pink3 on grey15]strict[/]. Don't add a compute instance if it breaks the grouped-together or spread-apart model set by your [italic deep_pink3 on grey15]placement[i]group[/]type[/]. For example, with [italic deep_pink3 on grey15]anti-affinity:local[/] as your [italic deep_pink3 on grey15]placement[i]group[/]type[/], assume it already has three qualifying compute instances on separate hosts, to support the spread-apart model. If a fourth compute instance is assigned that's on the same host as one of the existing three, an error is thrown and the system won't add it. Ensures the placement group stays compliant with your selected model.
- [italic deep_pink3 on grey15]flexible[/]. Add a new compute instance, even if it breaks the grouped-together or spread-apart model set by your [italic deep_pink3 on grey15]placement[i]group[/]type[/]. Breaking the model makes the placement group non-compliant. You need to wait for Akamai to move the offending compute instances to make the group compliant again, once the necessary capacity is available in the region. Offers flexibility to add future compute instances if compliance isn't an immediate concern.

> 📘
>
> Once you create a placement group, you can't change its [italic deep_pink3 on grey15]placement[i]group[/]policy[/] setting.

* `--placement_group_type` - How compute instances are distributed in your placement group. A [italic deep_pink3 on grey15]placement[i]group[/]type[/] using anti-affinity ([italic deep_pink3 on grey15]anti-affinity:local[/]) places compute instances in separate hosts, but still in the same region. This best supports the spread-apart model for high availability. A [italic deep_pink3 on grey15]placement[i]group[/]type[/] using affinity places compute instances physically close together, possibly on the same host. This supports the grouped-together model for low-latency.

> 📘
>
> Currently, only [italic deep_pink3 on grey15]anti_affinity:local[/] is available for [italic deep_pink3 on grey15]placement[i]group[/]type[/].

* `--region` - The data center that houses the compute instances you want to add to your placement group. Run the [List Linodes](https://techdocs.akamai.com/linode-api/reference/get-linode-instances) operation to view your compute instances and store the [italic deep_pink3 on grey15]region[/] identifier.



