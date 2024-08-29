# linode-cli images create (Create an image)



Captures a private, gold-master image from a Linode disk

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-image

## Samples

```shell
linode-cli images create \
  --label this_is_a_label \
  --description "A longer description \
    of the image" \
  --disk_id 123
```





## Arguments

* `--cloud_init` - Whether this image supports [cloud-init](https://www.linode.com/docs/guides/write-files-with-cloud-init/).

* `--description` - A detailed description of this image.

* `--disk_id` - The ID of the Linode Disk that this image will be created from.

* `--label` - A short title of this image. Defaults to the label of the Disk it is being created from if not provided.

* `--tags` - Tags used for organizational purposes. A tag can be from 3 to 100 characters long, and an image can have a maximum of 500 total tags.



