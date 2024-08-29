# linode-cli linodes create (Create a Linode)



Creates a Linode Instance on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-linode-instance

## Samples

```shell
linode-cli linodes create \
  --label linode123 \
  --root_pass aComplex@Password \
  --booted true \
  --stackscript_id 10079 \
  --stackscript_data '{"gh_username": "linode"}' \
  --region us-east \
  --disk_encryption enabled\
  --placement_group.id 528 \
  --type g6-standard-2 \
  --authorized_keys "ssh-rsa AAAA_valid_public_ssh_key_123456785== user@their-computer" \
  --authorized_users "myUser" \
  --authorized_users "secondaryUser" \
  --metadata.user_data "I2Nsb3VkLWNvbmZpZw==" \
  --firewall_id 9000
```





## Arguments

* `--authorized_keys` - [b]Write-only[/] A list of public SSH keys that will be automatically appended to the root user's [italic deep_pink3 on grey15]~/.ssh/authorized_keys[/] file when deploying from an Image.

* `--authorized_users` - [b]Write-only[/] A list of usernames. If the usernames have associated SSH keys, the keys will be appended to the root users [italic deep_pink3 on grey15]~/.ssh/authorized_keys[/] file automatically when deploying from an Image.

* `--backup_id` - A Backup ID from another Linode's available backups. Your User must have [italic deep_pink3 on grey15]read_write[/] access to that Linode, the Backup must have a [italic deep_pink3 on grey15]status[/] of [italic deep_pink3 on grey15]successful[/], and the Linode must be deployed to the same [italic deep_pink3 on grey15]region[/] as the Backup. Run [List backups](https://techdocs.akamai.com/linode-api/reference/get-backups) for a Linode's available backups.

This field and the [italic deep_pink3 on grey15]image[/] field are mutually exclusive.

* `--backups_enabled` - If this field is set to [italic deep_pink3 on grey15]true[/], the created Linode will automatically be enrolled in the Linode Backup service. This will incur an additional charge. The cost for the Backup service is dependent on the Type of Linode deployed.

This option is always treated as [italic deep_pink3 on grey15]true[/] if the account-wide [italic deep_pink3 on grey15]backups_enabled[/] setting is [italic deep_pink3 on grey15]true[/].  See [Get account settings](https://techdocs.akamai.com/linode-api/reference/get-account-settings) for more information.

Backup pricing is included in the response from [List types](https://techdocs.akamai.com/linode-api/reference/get-linode-types)

* `--booted` - [b]Write-only[/] This field defaults to [italic deep_pink3 on grey15]true[/] if the Linode is created with an Image or from a Backup. If it is deployed from an Image or a Backup and you wish it to remain [italic deep_pink3 on grey15]offline[/] after deployment, set this to [italic deep_pink3 on grey15]false[/].

* `--firewall_id` - The [italic deep_pink3 on grey15]id[/] of the Firewall to attach this Linode to upon creation.

* `--group` - [b]Filterable[/] A deprecated property denoting a group label for this Linode.

* `--image` - An Image ID to deploy the Linode Disk from.

Run the [List images](https://techdocs.akamai.com/linode-api/reference/get-images) operation with authentication to view all available Images. Official Linode Images start with [italic deep_pink3 on grey15]linode/[/], while your Account's Images start with [italic deep_pink3 on grey15]private/[/]. Creating a disk from a Private Image requires [italic deep_pink3 on grey15]read_only[/] or [italic deep_pink3 on grey15]read_write[/] permissions for that Image. Run the [Update a user's grants](https://techdocs.akamai.com/linode-api/reference/put-user-grants) operation to adjust permissions for an Account Image.

* `--interfaces` - The Network Interface to apply to this Linode's configuration profile.

  * `--interfaces.active` - Returns [italic deep_pink3 on grey15]true[/] if the Interface is in use, meaning that Compute Instance has been booted using the Configuration Profile to which the Interface belongs. Otherwise returns [italic deep_pink3 on grey15]false[/].

  * `--interfaces.id` - [b]Read-only[/] The unique ID representing this Interface.

  * `--interfaces.ip_ranges` - An array of IPv4 CIDR VPC Subnet ranges that are routed to this Interface.

- Array items are only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- This must be empty for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Addresses in submitted ranges must not already be actively assigned.
- Submitting values replaces any existing values.
- Submitting an empty array removes any existing values.
- Omitting this property results in no change to existing values.

  * `--interfaces.ipam_address` - This Network Interface's private IP address in Classless Inter-Domain Routing (CIDR) notation.

For [italic deep_pink3 on grey15]vlan[/] purpose Interfaces:

- Must be unique among the Linode's Interfaces to avoid conflicting addresses.
- Should be unique among devices attached to the VLAN to avoid conflict.
- The Linode is configured to use this address for the associated Interface upon reboot if Network Helper is enabled. If Network Helper is disabled, the address can be enabled with [manual static IP configuration](https://www.linode.com/docs/guides/manual-network-configuration/).

For [italic deep_pink3 on grey15]public[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

For [italic deep_pink3 on grey15]vpc[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

  * `--interfaces.ipv4.nat_1_1` - The 1:1 NAT IPv4 address, used to associate a public IPv4 address with the VPC Subnet IPv4 address assigned to this Interface.

- Only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns [italic deep_pink3 on grey15]null[/] if no 1:1 NAT is set for a [italic deep_pink3 on grey15]vpc[/] type Interface.
- Returns an empty string ([italic deep_pink3 on grey15]""[/]) for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Setting this value to [italic deep_pink3 on grey15]any[/] enables the Linode's assigned public IPv4 address on this Interface and establishes a 1:1 NAT between the public IPv4 and VPC Subnet IPv4 addresses.
- Setting the value to a specific public IPv4 address that is assigned to the Linode enables a 1:1 NAT between that address and the VPC Subnet IPv4 address.
- The public IPv4 address can't be shared with another Linode.
- If omitted, set to [italic deep_pink3 on grey15]null[/], or set to an empty string ([italic deep_pink3 on grey15]""[/]), no 1:1 NAT is established.

[b]Note[/]. When creating a new compute-instance, you can't set this to a specific IPv4 address. When a new compute instance is created, the network establishes a public IPv4 address for it. Since this address doesn't exist yet, you can't include a custom IPv4 address to change it. Once your compute instances is created, you can [update your configuration profile interface](https://www.linode.com/docs/api/linode-instances/#configuration-profile-interface-update) to change the [italic deep_pink3 on grey15]nat[i]1[/]1[/] address.

  * `--interfaces.ipv4.vpc` - The VPC Subnet IPv4 address for this Interface.

- Only allowed for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns an empty string ([italic deep_pink3 on grey15]""[/]) for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

For requests:

- Must not already be actively assigned as an address or within a range to any Linodes.
- Must not be the first two or last two addresses in the Subnet IPv4 Range.
- If omitted, a valid address within the Subnet IPv4 range is automatically assigned.

  * `--interfaces.label` - [b]Filterable[/] The name of this Interface.

For [italic deep_pink3 on grey15]vlan[/] purpose Interfaces:

- Required.
- Must be unique among the Linode's Interfaces (a Linode cannot be attached to the same VLAN multiple times).
- Can only contain ASCII letters, numbers, and hyphens ([italic deep_pink3 on grey15]-[/]). You can't use two consecutive hyphens ([italic deep_pink3 on grey15]--[/]).
- If the VLAN label is new, a VLAN is created. Up to 10 VLANs can be created in each data center region. To view your active VLANs, run the [List VLANs](https://techdocs.akamai.com/linode-api/reference/get-vlans) operation.

For [italic deep_pink3 on grey15]public[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

For [italic deep_pink3 on grey15]vpc[/] purpose Interfaces:

- In requests, must be an empty string ([italic deep_pink3 on grey15]""[/]) or [italic deep_pink3 on grey15]null[/] if included.
- In responses, always returns [italic deep_pink3 on grey15]null[/].

  * `--interfaces.primary` - The primary Interface is configured as the default route to the Linode.

Each Configuration Profile can have up to one [italic deep_pink3 on grey15]"primary": true[/] Interface at a time.

Must be [italic deep_pink3 on grey15]false[/] for [italic deep_pink3 on grey15]vlan[/] type Interfaces.

If no Interface is configured as the primary, the first non-[italic deep_pink3 on grey15]vlan[/] type Interface in the [italic deep_pink3 on grey15]interfaces[/] array is automatically treated as the primary Interface.

  * `--interfaces.purpose` - The type of Interface.

- [italic deep_pink3 on grey15]public[/]
  - Only one [italic deep_pink3 on grey15]public[/] Interface per Linode can be defined.
  - The Linode's default public IPv4 address is assigned to the [italic deep_pink3 on grey15]public[/] Interface.
  - A Linode must have a public Interface in the first/eth0 position to be reachable via the public internet upon boot without additional system configuration. If no [italic deep_pink3 on grey15]public[/] Interface is configured, the Linode is not directly reachable via the public internet. In this case, access can only be established via [LISH](https://www.linode.com/docs/products/compute/compute-instances/guides/lish/) or other Linodes connected to the same VLAN or VPC.

- [italic deep_pink3 on grey15]vlan[/]
  - Configuring a [italic deep_pink3 on grey15]vlan[/] purpose Interface attaches this Linode to the VLAN with the specified [italic deep_pink3 on grey15]label[/].
  - The Linode is configured to use the specified [italic deep_pink3 on grey15]ipam_address[/], if any.

- [italic deep_pink3 on grey15]vpc[/]
  - Configuring a [italic deep_pink3 on grey15]vpc[/] purpose Interface attaches this Linode to the existing VPC Subnet with the specified [italic deep_pink3 on grey15]subnet_id[/].
  - When the Interface is activated, the Linode is configured to use an IP address from the range in the assigned VPC Subnet. See [italic deep_pink3 on grey15]ipv4.vpc[/] for more information.

  * `--interfaces.subnet_id` - The [italic deep_pink3 on grey15]id[/] of the VPC Subnet for this Interface.

In requests, this value is used to assign a Linode to a VPC Subnet.

- Required for [italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Returns [italic deep_pink3 on grey15]null[/] for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.
- Once a VPC Subnet is assigned to an Interface, it cannot be updated.
- The Linode must be rebooted with the Interface's Configuration Profile to complete assignment to a VPC Subnet.

  * `--interfaces.vpc_id` - [b]Read-only[/] The [italic deep_pink3 on grey15]id[/] of the VPC configured for this Interface. Returns [italic deep_pink3 on grey15]null[/] for non-[italic deep_pink3 on grey15]vpc[/] type Interfaces.

* `--label` - [b]Filterable[/] The Linode's label is for display purposes only. If no label is provided for a Linode, a default will be assigned.

Linode labels have the following constraints:

- Must begin and end with an alphanumeric character.
- May only consist of alphanumeric characters, hyphens ([italic deep_pink3 on grey15]-[/]), underscores ([italic deep_pink3 on grey15]_[/]) or periods ([italic deep_pink3 on grey15].[/]).
- Cannot have two hyphens ([italic deep_pink3 on grey15]--[/]), underscores ([italic deep_pink3 on grey15]__[/]) or periods ([italic deep_pink3 on grey15]..[/]) in a row.

* `--metadata.user_data` - Base64-encoded [cloud-config](https://www.linode.com/docs/products/compute/compute-instances/guides/metadata-cloud-config/) data.

Cannot be modified after provisioning. To update, use either the [Clone a Linode](https://techdocs.akamai.com/linode-api/reference/post-clone-linode-instance) or [Rebuild a Linode](https://techdocs.akamai.com/linode-api/reference/post-rebuild-linode-instance) operations.

Must not be included when cloning to an existing Linode.

Unencoded data must not exceed 65535 bytes, or about 16kb encoded.

* `--placement_group.id` - The placement group's ID. You need to provide it for all operations impacting it.

* `--private_ip` - If true, the created Linode will have private networking enabled and assigned a private IPv4 address.

* `--region` - The [region](https://techdocs.akamai.com/linode-api/reference/get-regions) where the Linode will be located.

* `--root_pass` - [b]Write-only[/] This sets the root user's password on a newly-created Linode Disk when deploying from an Image.

- [b]Required[/] when creating a Linode Disk from an Image, including when using a StackScript.

- Must meet a password strength score requirement that is calculated internally by the API. If the strength requirement is not met, you will receive a [italic deep_pink3 on grey15]Password does not meet strength requirement[/] error.

* `--stackscript_data` - This field is required only if the StackScript being deployed requires input data from the User for successful completion. See [User Defined Fields (UDFs)](https://www.linode.com/docs/products/tools/stackscripts/guides/write-a-custom-script/#declare-user-defined-fields-udfs) for more details.

This field is required to be valid JSON.

Total length cannot exceed 65,535 characters.

* `--stackscript_id` - A StackScript ID that will cause the referenced StackScript to be run during deployment of this Linode. A compatible [italic deep_pink3 on grey15]image[/] is required to use a StackScript. To get a list of available StackScript and their permitted Images, run [List StackScripts](https://techdocs.akamai.com/linode-api/reference/get-stack-scripts). This field cannot be used when deploying from a Backup or a Private Image.

* `--swap_size` - When deploying from an Image, this field is optional, otherwise it is ignored. This is used to set the swap disk size for the newly-created Linode.

* `--tags` - [b]Filterable[/] An array of tags applied to this object.  Tags are for organizational purposes only.

* `--type` - The [Linode type](https://techdocs.akamai.com/linode-api/reference/get-linode-types) of the Linode you are creating.



