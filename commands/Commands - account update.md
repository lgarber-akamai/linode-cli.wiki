# linode-cli account update (Update your account)



Updates contact and billing information related to your account

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-account

## Samples

```shell
linode-cli account update \
  --address_1 "123 Main St." \
  --address_2 "Suite 101" \
  --city Philadelphia \
  --company My Company \ LLC \
  --country US \
  --email jsmith@mycompany.com \
  --first_name John \
  --last_name Smith \
  --phone 555-555-1212 \
  --state PA \
  --tax_id ATU99999999 \
  --zip 19102
```





## Arguments

* `--active_promotions` - [b]Read-only[/] Promotions generally offer a set amount of credit that can be used toward your Linode services, and the promotion expires after a specified date. As well, a monthly cap on the promotional offer is set.

Simply put, a promotion offers a certain amount of credit  month, until either the expiration date is passed, or until the total promotional credit is used, whichever comes first.

  * `--active_promotions.credit_monthly_cap` - The amount available to spend per month.

  * `--active_promotions.credit_remaining` - The total amount of credit left for this promotion.

  * `--active_promotions.description` - A detailed description of this promotion.

  * `--active_promotions.expire_dt` - When this promotion's credits expire.

  * `--active_promotions.image_url` - The location of an image for this promotion.

  * `--active_promotions.service_type` - The service to which this promotion applies.

  * `--active_promotions.summary` - Short details of this promotion.

  * `--active_promotions.this_month_credit_remaining` - The amount of credit left for this month for this promotion.

* `--active_since` - [b]Read-only[/] The date and time the account was activated.

* `--address_1` - First line of this Account's billing address.

* `--address_2` - Second line of this Account's billing address.

* `--balance` - [b]Read-only[/] This Account's balance, in US dollars.

* `--balance_uninvoiced` - [b]Read-only[/] This Account's current estimated invoice in US dollars. This is not your final invoice balance. Transfer charges are not included in the estimate.

* `--billing_source` - [b]Read-only[/] The source of service charges for this Account, as determined by its relationship with Akamai. Accounts that are associated with Akamai-specific customers return a value of [italic deep_pink3 on grey15]akamai[/]. All other Accounts return a value of [italic deep_pink3 on grey15]linode[/].

* `--capabilities` - [b]Read-only[/] A list of capabilities your account supports.

* `--city` - The city for this Account's billing address.

* `--company` - The company name associated with this Account.

Must not include any of the following characters: [italic deep_pink3 on grey15]<[/] [italic deep_pink3 on grey15]>[/] [italic deep_pink3 on grey15]([/] [italic deep_pink3 on grey15])[/] [italic deep_pink3 on grey15]"[/] [italic deep_pink3 on grey15]=[/]

* `--country` - The two-letter ISO 3166 country code of this Account's billing address.

* `--credit_card` - [b]Read-only[/] Credit Card information associated with this Account.

* `--email` - The email address of the person associated with this Account.

* `--euuid` - [b]Read-only[/] An external unique identifier for this account.

* `--first_name` - The first name of the person associated with this Account.

Must not include any of the following characters: [italic deep_pink3 on grey15]<[/] [italic deep_pink3 on grey15]>[/] [italic deep_pink3 on grey15]([/] [italic deep_pink3 on grey15])[/] [italic deep_pink3 on grey15]"[/] [italic deep_pink3 on grey15]=[/]

* `--last_name` - The last name of the person associated with this Account.

Must not include any of the following characters: [italic deep_pink3 on grey15]<[/] [italic deep_pink3 on grey15]>[/] [italic deep_pink3 on grey15]([/] [italic deep_pink3 on grey15])[/] [italic deep_pink3 on grey15]"[/] [italic deep_pink3 on grey15]=[/]

* `--phone` - The phone number associated with this Account.

* `--state` - If billing address is in the United States (US) or Canada (CA), only the two-letter ISO 3166 State or Province code are accepted. If entering a US military address, state abbreviations (AA, AE, AP) should be entered. If the address is outside the US or CA, this is the Province associated with the Account's billing address.

* `--tax_id` - The tax identification number associated with this Account, for tax calculations in some countries. If you do not live in a country that collects tax, this should be an empty string ([italic deep_pink3 on grey15]""[/]).

* `--zip` - The zip code of this Account's billing address. The following restrictions apply:

- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]).
- Must not contain more than 9 letter or number characters.



