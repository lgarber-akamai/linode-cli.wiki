# linode-cli linodes disk-create (Create a disk)



Adds a new Disk to a Linode

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-add-linode-disk

## Samples

```shell
linode-cli linodes disk-create 123 \
  --size 1300 \
  --authorized_keys "ssh-rsa AAAA_valid_public_ssh_key_123456785== user@their-computer" \
  --authorized_users "myUser" \
  --authorized_users "secondaryUser" \
  --root_pass aComplex@Password \
  --image "linode/debian9" \
  --stackscript_id 10079 \
  --stackscript_data '{"gh_username": "linode"}'
```





## Arguments

* `--authorized_keys` - [b]Write-only[/] A list of public SSH keys that will be automatically appended to the root user's [italic deep_pink3 on grey15]~/.ssh/authorized_keys[/] file when deploying from an Image.

* `--authorized_users` - [b]Write-only[/] A list of usernames. If the usernames have associated SSH keys, the keys will be appended to the root users [italic deep_pink3 on grey15]~/.ssh/authorized_keys[/] file automatically when deploying from an Image.

* `--filesystem` - The Disk filesystem can be one of:

  - raw - No filesystem, just a raw binary stream.
  - swap - Linux swap area.
  - ext3 - The ext3 journaling filesystem for Linux.
  - ext4 - The ext4 journaling filesystem for Linux.
  - initrd - initrd (uncompressed initrd, ext2, max 32 MB).

* `--image` - An Image ID to deploy the Linode Disk from.

Run the [List images](https://techdocs.akamai.com/linode-api/reference/get-images) operation with authentication to view all available Images. Official Linode Images start with [italic deep_pink3 on grey15]linode/[/], while your Account's Images start with [italic deep_pink3 on grey15]private/[/]. Creating a disk from a Private Image requires [italic deep_pink3 on grey15]read_only[/] or [italic deep_pink3 on grey15]read_write[/] permissions for that Image. Run the [Update a user's grants](https://techdocs.akamai.com/linode-api/reference/put-user-grants) operation to adjust permissions for an Account Image.

* `--label` - [b]Filterable[/] The Disk's label is for display purposes only.

* `--root_pass` - [b]Write-only[/] This sets the root user's password on a newly-created Linode Disk when deploying from an Image.

- [b]Required[/] when creating a Linode Disk from an Image, including when using a StackScript.

- Must meet a password strength score requirement that is calculated internally by the API. If the strength requirement is not met, you will receive a [italic deep_pink3 on grey15]Password does not meet strength requirement[/] error.

* `--size` - [b]Filterable[/] The size of the Disk in MB.

Images require a minimum size. Run the [Get an image](https://techdocs.akamai.com/linode-api/reference/get-image) operation to view its size.

* `--stackscript_data` - This field is required only if the StackScript being deployed requires input data from the User for successful completion. See [User Defined Fields (UDFs)](https://www.linode.com/docs/products/tools/stackscripts/guides/write-a-custom-script/#declare-user-defined-fields-udfs) for more details.

This field is required to be valid JSON.

Total length cannot exceed 65,535 characters.

* `--stackscript_id` - A StackScript ID that will cause the referenced StackScript to be run during deployment of this Linode. A compatible [italic deep_pink3 on grey15]image[/] is required to use a StackScript. To get a list of available StackScript and their permitted Images, run [List StackScripts](https://techdocs.akamai.com/linode-api/reference/get-stack-scripts). This field cannot be used when deploying from a Backup or a Private Image.



