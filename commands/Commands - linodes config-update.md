# linode-cli linodes config-update (Update a config profile)



Updates a Configuration profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-linode-config

## Samples

```shell
linode-cli linodes config-update 123 23456 \
  --kernel "linode/latest-64bit" \
  --comments "This is my main Config" \
  --memory_limit 2048 \
  --run_level default \
  --virt_mode paravirt \
  --helpers.updatedb_disabled true \
  --helpers.distro true \
  --helpers.modules_dep true \
  --helpers.network true \
  --helpers.devtmpfs_automount false \
  --label "My Config" \
  --devices.sda.disk_id 123456 \
  --devices.sdb.disk_id 123457
```





## Arguments

* `--comments` - Optional field for arbitrary User comments on this Config.

* `--devices.sda.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sda.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdb.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdb.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdc.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdc.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdd.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdd.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sde.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sde.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdf.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdf.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdg.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdg.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--devices.sdh.disk_id` - The Disk ID, or [italic deep_pink3 on grey15]null[/] if a Volume is assigned to this slot.

* `--devices.sdh.volume_id` - The Volume ID, or [italic deep_pink3 on grey15]null[/] if a Disk is assigned to this slot.

* `--helpers.devtmpfs_automount` - Populates the /dev directory early during boot without udev.  Defaults to false.

* `--helpers.distro` - Helps maintain correct inittab/upstart console device.

* `--helpers.modules_dep` - Creates a modules dependency file for the Kernel you run.

* `--helpers.network` - Automatically configures static networking.

* `--helpers.updatedb_disabled` - Disables updatedb cron job to avoid disk thrashing.

* `--id` - [b]Read-only[/] The ID of this Config.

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

* `--kernel` - A Kernel ID to boot a Linode with. Here are examples of commonly-used kernels:

- [italic deep_pink3 on grey15]linode/latest-64bit[/] (default): Our latest kernel at the time of instance boot/reboot.
- [italic deep_pink3 on grey15]linode/grub2[/]: The upstream distribution-supplied kernel that is installed on the primary disk, or a custom kernel if installed.
- [italic deep_pink3 on grey15]linode/direct-disk[/]: The MBR (Master Boot Record) of the primary disk/root device, used instead of a Linux kernel.

For a complete list of options, run the [List kernels](https://techdocs.akamai.com/linode-api/reference/get-kernels) operation.

* `--label` - [b]Filterable[/] The Config's label is for display purposes only.

* `--memory_limit` - Defaults to the total RAM of the Linode.

* `--root_device` - The root device to boot.

- If no value or an invalid value is provided, root device will default to [italic deep_pink3 on grey15]/dev/sda[/].
- If the device specified at the root device location is not mounted, the Linode will not boot until a device is mounted.

* `--run_level` - Defines the state of your Linode after booting. Defaults to [italic deep_pink3 on grey15]default[/].

* `--virt_mode` - Controls the virtualization mode. Defaults to [italic deep_pink3 on grey15]paravirt[/].

- [italic deep_pink3 on grey15]paravirt[/] is suitable for most cases. Linodes running in paravirt mode share some qualities with the host, ultimately making it run faster since there is less transition between it and the host.
- [italic deep_pink3 on grey15]fullvirt[/] affords more customization, but is slower because 100% of the VM is virtualized.



