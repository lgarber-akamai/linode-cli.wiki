# linode-cli stackscripts create (Create a StackScript)



Creates a StackScript in your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-add-stack-script

## Samples

```shell
linode-cli stackscripts create \
  --label a-stackscript \
  --description "This StackScript install and configures MySQL" \
  --images "linode/debian9" \
  --images "linode/debian8" \
  --is_public true \
  --rev_note "Set up MySQL" \
  --script '#!/bin/bash'
```





## Arguments

* `--created` - [b]Read-only[/] The date this StackScript was created.

* `--deployments_active` - [b]Read-only[/] Count of currently active, deployed Linodes created from this StackScript.

* `--deployments_total` - [b]Filterable[/], [b]Read-only[/] The total number of times this StackScript has been deployed.

* `--description` - [b]Filterable[/] A description for the StackScript.

* `--id` - [b]Read-only[/] The unique ID of this StackScript.

* `--images` - An array of Image IDs. These are the Images that can be deployed with this StackScript.

[italic deep_pink3 on grey15]any/all[/] indicates that all available Images, including private Images, are accepted.

* `--is_public` - [b]Filterable[/] This determines whether other users can use your StackScript. __Once a StackScript is made public, it cannot be made private.__

* `--label` - [b]Filterable[/] The StackScript's label is for display purposes only.

* `--mine` - [b]Filterable[/], [b]Read-only[/] Returns [italic deep_pink3 on grey15]true[/] if this StackScript is owned by the account of the user making the request, and the user making the request is unrestricted or has access to this StackScript.

* `--rev_note` - [b]Filterable[/] This field allows you to add notes for the set of revisions made to this StackScript.

* `--script` - The script to execute when provisioning a new Linode with this StackScript.

* `--updated` - [b]Read-only[/] The date this StackScript was last updated.

* `--user_defined_fields` - A custom field defined by the User with a special syntax within a StackScript. Derived from the contents of the script.

  * `--user_defined_fields.default` - [b]Read-only[/] The default value.  If not specified, this value will be used.

  * `--user_defined_fields.example` - [b]Read-only[/] An example value for the field.

  * `--user_defined_fields.label` - [b]Read-only[/] A human-readable label for the field that will serve as the input prompt for entering the value during deployment.

  * `--user_defined_fields.manyOf` - [b]Read-only[/] A list of acceptable values for the field in any quantity, combination or order.

  * `--user_defined_fields.name` - [b]Read-only[/] The name of the field.

  * `--user_defined_fields.oneOf` - [b]Read-only[/] A list of acceptable single values for the field.

* `--user_gravatar_id` - [b]Read-only[/] The Gravatar ID for the User who created the StackScript.

* `--username` - [b]Read-only[/] The User who created the StackScript.



