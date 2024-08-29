# linode-cli images update (Update an image)



Updates a private image that you have permission to `read_write`

API Documentation: https://techdocs.akamai.com/linode-api/reference/put-image

## Samples

```shell
linode-cli images update private/12345 \
  --label "My gold-master image" \
  --description "The detailed description \
    of my image."
```





## Arguments

* `--capabilities` - [b]Read-only[/] A list of the possible capabilities of this image.

- [italic deep_pink3 on grey15]cloud-init[/]. The image supports the cloud-init multi-distribution method with our [Metadata service](https://www.linode.com/docs/products/compute/compute-instances/guides/metadata/#troubleshoot-metadata-and-cloud-init). This only applies to public images.

- [italic deep_pink3 on grey15]distributed-sites[/]. Whether the image can be used in distributed compute regions. Compared to a core compute region, distributed compute regions offer limited functionality, but they're globally distributed. Your image can be geographically closer to you, potentially letting you deploy it quicker.

* `--created` - [b]Read-only[/] When this image was created.

* `--created_by` - [b]Read-only[/] The name of the user who created this image, or [italic deep_pink3 on grey15]linode[/] for public images.

* `--deprecated` - [b]Filterable[/], [b]Read-only[/] Whether this image is deprecated. Only public images can be deprecated.

* `--description` - A detailed description of this image.

* `--eol` - [b]Read-only[/] The date of the public image's planned removal from service. This is [italic deep_pink3 on grey15]null[/] for private images.

* `--expiry` - [b]Read-only[/] Only images created automatically from a deleted compute instance (type=automatic) expire. This is [italic deep_pink3 on grey15]null[/] for private images.

* `--id` - [b]Read-only[/] The unique identifier for each image.

* `--is_public` - [b]Filterable[/], [b]Read-only[/] Revealed as [italic deep_pink3 on grey15]true[/] if the image is a public distribution image. Private, account-specific images are listed as [italic deep_pink3 on grey15]false[/].

* `--label` - [b]Filterable[/] A short description of the image.

* `--regions` - 

  * `--regions.region` - The unique identifier for the core compute or distributed compute region where this image is located.

  * `--regions.status` - The status of the image in this [italic deep_pink3 on grey15]region[/]. Possible values are [italic deep_pink3 on grey15]available[/], [italic deep_pink3 on grey15]creating[/], [italic deep_pink3 on grey15]pending[/], [italic deep_pink3 on grey15]pending deletion[/], [italic deep_pink3 on grey15]pending replication[/], or [italic deep_pink3 on grey15]replicating[/].

* `--size` - [b]Filterable[/], [b]Read-only[/] The minimum size in MB this image needs to deploy.

* `--status` - [b]Filterable[/], [b]Read-only[/] The current status of the image. Possible values are [italic deep_pink3 on grey15]available[/], [italic deep_pink3 on grey15]creating[/], and [italic deep_pink3 on grey15]pending_upload[/].

> 📘
>
> The [italic deep_pink3 on grey15]+order_by[/] and [italic deep_pink3 on grey15]+order[/] operators are not available when [filtering](https://techdocs.akamai.com/linode-api/reference/filtering-and-sorting) on this key.

* `--tags` - [b]Filterable[/] Tags used for organizational purposes. A tag can be from 3 to 100 characters long, and an image can have a maximum of 500 total tags.

* `--total_size` - [b]Read-only[/] The total size in bytes of all instances of this image, in all [italic deep_pink3 on grey15]regions[/].

> 📘
>
> This object is empty for existing images. It's intended for use with future functionality.

* `--type` - [b]Filterable[/], [b]Read-only[/] How the image was created. Create a [italic deep_pink3 on grey15]manual[/] image at any time. An [italic deep_pink3 on grey15]automatic[/] image is created automatically from a deleted compute instance.

* `--updated` - [b]Read-only[/] When this image was last updated.

* `--vendor` - [b]Filterable[/], [b]Read-only[/] The upstream distribution vendor. This is [italic deep_pink3 on grey15]null[/] for private images.



