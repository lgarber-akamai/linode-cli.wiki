# linode-cli account payment-create (Make a payment)



Makes a Payment to your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-payment

## Samples

```shell
linode-cli account payment-create \
  --usd 120.50 \
  --payment_method_id 123
```





## Arguments

* `--payment_method_id` - The ID of the Payment Method to apply to the Payment.

* `--usd` - The amount in US Dollars of the Payment.

- Can begin with or without [italic deep_pink3 on grey15]$[/].
- Commas ([italic deep_pink3 on grey15],[/]) are not accepted.
- Must end with a decimal expression, such as [italic deep_pink3 on grey15].00[/] or [italic deep_pink3 on grey15].99[/].
- Minimum: [italic deep_pink3 on grey15]$5.00[/] or the Account balance, whichever is lower.
- Maximum: [italic deep_pink3 on grey15]$2000.00[/] or the Account balance up to [italic deep_pink3 on grey15]$50000.00[/], whichever is greater.



