# linode-cli longview plan-update (Update a Longview plan)



Update your Longview plan to that of the given subscription ID

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-longview-plan

## Samples

```shell
linode-cli longview plan-update --longview_subscription longview-10
```





## Arguments

* `--longview_subscription` - The subscription ID for a particular Longview plan. A value of [italic deep_pink3 on grey15]null[/] corresponds to Longview Free. You can send a request to the [List Longview subscriptions](https://techdocs.akamai.com/linode-api/reference/get-longview-subscriptions) operation to receive the details of each plan.



