# linode-cli linodes config-interfaces-order (Reorder configuration profile interfaces)



Reorders the existing Interfaces of a Configuration Profile

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-linode-config-interfaces

## Samples

```shell
linode-cli linodes config-interfaces-order $linodeId $configId \
  --ids 101 --ids 102 --ids 103
```





## Arguments

* `--ids` - An ordered array of existing Configuration Profile Interface [italic deep_pink3 on grey15]id[/]s.

- All current Interface [italic deep_pink3 on grey15]id[/]s must be present in the array.
- If the Configuration Profile contains Interfaces and is active on the Linode, the Linode must first be shut down prior to running this operation.
- Reordering takes effect after rebooting the Linode with this Configuration Profile.

The position in the array determines which of the Linode's network Interfaces is configured:

- First [0]:  eth0
- Second [1]: eth1
- Third [2]:  eth2



