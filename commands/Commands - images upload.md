# linode-cli images upload (Upload an image)



Creates a new private image instance and returns a URL as the `upload_to` object in the response

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-upload-image

## Samples

```shell
# Upload the image file in a single step
linode-cli image-upload \
  --description "Optional details about the Image" \
  --label "Example Image" \
  --region us-east \
  /path/to/image-file.img.gz

# Returns the upload_to URL
linode-cli images upload \
  --description "Optional details about the Image" \
  --label "Example Image" \
  --region us-east
```





## Arguments

* `--cloud_init` - Whether the uploaded Image supports cloud-init.

* `--description` - Description for the uploaded image.

* `--label` - Label for the uploaded image.

* `--region` - The region to upload to. Once uploaded, the image can be used in any region.

* `--tags` - Tags you can use to organize images. A tag can be from 3 to 100 characters long, and an image can have a maximum of 500 total tags.



