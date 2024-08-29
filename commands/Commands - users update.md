# linode-cli users update (Update a user)



Update information about a user on your account, including its restricted status

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-user

## Samples

```shell
linode-cli users update example_user \
  --username example_user \
  --email example@linode.com \
  --restricted true
```





## Arguments

* `--email` - The email address for the User. Linode sends emails to this address for account management communications. May be used for other communications as configured.

* `--last_login` - [b]Read-only[/] Information for the most recent login attempt for this User.

[italic deep_pink3 on grey15]null[/] if no login attempts have been made since creation of this User.

Run the [List user logins](https://techdocs.akamai.com/linode-api/reference/get-account-logins) operation for additional login information.

* `--password_created` - [b]Read-only[/] The date and time when this User's current password was created.

User passwords are first created during the Account sign-up process, and updated using the [Reset Password](https://login.linode.com/forgot/password) webpage.

[italic deep_pink3 on grey15]null[/] if this User has not created a password yet.

* `--restricted` - If true, the User must be granted access to perform actions or access entities on this Account. Run [List a user's grants](https://techdocs.akamai.com/linode-api/reference/get-user-grants) for details on how to configure grants for a restricted User.

* `--ssh_keys` - [b]Read-only[/] A list of SSH Key labels added by this User.

Users can add keys with the [Add an SSH key](https://techdocs.akamai.com/linode-api/reference/post-add-ssh-key) operation.

These keys are deployed when this User is included in the [italic deep_pink3 on grey15]authorized_users[/] field of the following requests:

- [Create a Linode](https://techdocs.akamai.com/linode-api/reference/post-linode-instance)
- [Rebuild a Linode](https://techdocs.akamai.com/linode-api/reference/post-rebuild-linode-instance)
- [Create a disk](https://techdocs.akamai.com/linode-api/reference/post-add-linode-disk)

* `--tfa_enabled` - [b]Read-only[/] A boolean value indicating if the User has Two Factor Authentication (TFA) enabled. Run the [Create a two factor secret](https://techdocs.akamai.com/linode-api/reference/post-tfa-enable) operation to enable TFA.

* `--username` - [b]Filterable[/] The User's username. This is used for logging in, and may also be displayed alongside actions the User performs (for example, in Events or public StackScripts).

* `--verified_phone_number` - [b]Read-only[/] The phone number verified for this User Profile with the [Verify a phone number](https://techdocs.akamai.com/linode-api/reference/post-profile-phone-number-verify) operation.

[italic deep_pink3 on grey15]null[/] if this User Profile has no verified phone number.



