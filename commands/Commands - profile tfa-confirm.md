# linode-cli profile tfa-confirm (Enable two factor authentication)



Confirms that you can successfully generate Two Factor codes and enables TFA on your Account

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-tfa-confirm

## Samples

```shell
linode-cli profile tfa-confirm \
  --tfa_code 213456
```





## Arguments

* `--tfa_code` - The Two Factor code you generated with your Two Factor secret. These codes are time-based, so be sure it is current.



