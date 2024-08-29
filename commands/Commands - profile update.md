# linode-cli profile update (Update a profile)



Update information in your Profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-profile

## Samples

```shell
linode-cli profile update \
  --email example-user@gmail.com \
  --timezone US/Eastern \
  --email_notifications true \
  --list_auth_method keys_only \
  --two_factor_auth true \
  --restricted false
```





## Arguments

* `--authentication_type` - [b]Read-only[/] This account's Cloud Manager authentication type. Authentication types are chosen through Cloud Manager and authorized when logging into your account. These authentication types are either the user's password (in conjunction with their username), or the name of their identity provider such as GitHub. For example, if a user:

- Has never used Third-Party Authentication, their authentication type will be [italic deep_pink3 on grey15]password[/].
- Is using Third-Party Authentication, their authentication type will be the name of their Identity Provider (eg. [italic deep_pink3 on grey15]github[/]).
- Has used Third-Party Authentication and has since revoked it, their authentication type will be [italic deep_pink3 on grey15]password[/].

[b]Note[/]. This functionality may not yet be available in Cloud Manager. See the [Cloud Manager Changelog](https://www.linode.com/docs/products/tools/cloud-manager/release-notes/) for the latest updates.

* `--authorized_keys` - The list of SSH Keys authorized to use Lish for your User. This value is ignored if [italic deep_pink3 on grey15]lish[i]auth[/]method[/] is [italic deep_pink3 on grey15]disabled[/].

* `--email` - Your email address.  This address will be used for communication with Linode as necessary.

* `--email_notifications` - If true, you will receive email notifications about account activity.  If false, you may still receive business-critical communications through email.

* `--ip_whitelist_enabled` - If true, logins for your User will only be allowed from whitelisted IPs. This setting is currently deprecated, and cannot be enabled. If you disable this setting, you will not be able to re-enable it.

* `--lish_auth_method` - The authentication methods that are allowed when connecting to [the Linode Shell (Lish)](https://www.linode.com/docs/guides/lish/).

- [italic deep_pink3 on grey15]keys_only[/] is the most secure if you intend to use Lish.
- [italic deep_pink3 on grey15]disabled[/] is recommended if you do not intend to use Lish at all.
- If this account's Cloud Manager authentication type is set to a Third-Party Authentication method, [italic deep_pink3 on grey15]password_keys[/] cannot be used as your Lish authentication method. To view this account's Cloud Manager [italic deep_pink3 on grey15]authentication_type[/] field, send a request to the [Get a profile](https://techdocs.akamai.com/linode-api/reference/get-profile) operation.

* `--referrals` - [b]Read-only[/] Information about your status in our referral program.

This information becomes accessible after this Profile's Account has established at least $25.00 USD of total payments.

* `--restricted` - If true, your User has restrictions on what can be accessed on your Account. To get details on what entities/actions you can access/perform, run [List grants](https://techdocs.akamai.com/linode-api/reference/get-profile-grants).

* `--timezone` - The timezone you prefer to see times in. This is not used by the API directly. It is provided for the benefit of clients such as the Linode Cloud Manager and other clients built on the API. All times returned by the API are in UTC.

* `--two_factor_auth` - If true, logins from untrusted computers will require Two Factor Authentication.  Run [Create a two factor secret](https://techdocs.akamai.com/linode-api/reference/post-tfa-enable) to enable Two Factor Authentication.

* `--uid` - [b]Read-only[/] Your unique ID in our system. This value will never change, and can safely be used to identify your User.

* `--username` - [b]Read-only[/] Your username, used for logging in to our system.

* `--verified_phone_number` - [b]Read-only[/] The phone number verified for this Profile with the [Verify a phone number](https://techdocs.akamai.com/linode-api/reference/post-profile-phone-number-verify) operation.

[italic deep_pink3 on grey15]null[/] if this Profile has no verified phone number.



