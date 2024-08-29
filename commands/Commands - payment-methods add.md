# linode-cli payment-methods add (Add a payment method)



Adds a Payment Method to your Account with the option to set it as the default method

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-payment-method

## Samples

```shell
linode-cli payment-methods add \
  --type credit_card \
  --is_default true \
  --data.card_number 4111111111111111 \
  --data.expiry_month 11 \
  --data.expiry_year 2020 \
  --data.cvv 111
```





## Arguments

* `--data.card_number` - Your credit card number. No spaces or hyphens ([italic deep_pink3 on grey15]-[/]) allowed.

* `--data.cvv` - CVV (Card Verification Value) of the credit card, typically found on the back of the card.

* `--data.expiry_month` - A value from 1-12 representing the expiration month of your credit card.

  - 1 = January
  - 2 = February
  - 3 = March
  - Etc.

* `--data.expiry_year` - A four-digit integer representing the expiration year of your credit card.

The combination of [italic deep_pink3 on grey15]expiry_month[/] and [italic deep_pink3 on grey15]expiry_year[/] must result in a month/year combination of the current month or in the future. An expiration date set in the past is invalid.

* `--is_default` - Whether this Payment Method is the default method for automatically processing service charges.

* `--type` - The type of Payment Method.

Alternative Payment Methods including Google Pay and PayPal can be added using the Cloud Manager. See the [Manage Payment Methods](https://www.linode.com/docs/products/platform/billing/guides/payment-methods/) guide
for details and instructions.



