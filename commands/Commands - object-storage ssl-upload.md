# linode-cli object-storage ssl-upload (Upload an Object Storage TLS/SSL certificate)



Upload a TLS/SSL certificate and private key to be served when you visit your Object Storage bucket via HTTPS

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-object-storage-ssl

## Samples

```shell
linode-cli object-storage ssl-upload \
  us-east-1 example-bucket \
  --certificate "-----BEGIN CERTIFICATE-----
                 CERTIFICATE_INFORMATION
                 -----END CERTIFICATE-----" \
  --private_key "-----BEGIN PRIVATE KEY-----
                 PRIVATE_KEY_INFORMATION
                 -----END PRIVATE KEY-----"
```





## Arguments

* `--certificate` - Your Base64 encoded and PEM formatted SSL certificate.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI)

* `--private_key` - The private key associated with this TLS/SSL certificate.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI)



