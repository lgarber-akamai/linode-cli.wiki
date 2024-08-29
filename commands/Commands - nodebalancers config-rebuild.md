# linode-cli nodebalancers config-rebuild (Rebuild a config)



Rebuilds a NodeBalancer Config and its Nodes that you have permission to modify

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-rebuild-node-balancer-config

## Samples

```shell
linode-cli nodebalancers config-rebuild \
  12345 4567 \
  --port 443 \
  --protocol https \
  --algorithm roundrobin \
  --stickiness http_cookie \
  --check http_body \
  --check_interval 90 \
  --check_timeout 10 \
  --check_attempts 3 \
  --check_path "/test" \
  --check_body "it works" \
  --check_passive true \
  --proxy_protocol "none" \
  --ssl_cert "-----BEGIN CERTIFICATE-----
              CERTIFICATE_INFORMATION
              -----END CERTIFICATE-----" \
  --ssl_key "-----BEGIN PRIVATE KEY-----
             PRIVATE_KEY_INFORMATION
             -----END PRIVATE KEY-----" \
  --cipher_suite recommended \
  --nodes '{"address":"192.168.210.120:80","label":"node1","weight":50,"mode":"accept"}' \
  --nodes '{"address":"192.168.210.122:80","label":"node2","weight":50,"mode":"accept"}'
```





## Arguments

* `--algorithm` - What algorithm this NodeBalancer should use for routing traffic to backends.

* `--check` - The type of check to perform against backends to ensure they are serving requests. This is used to determine if backends are up or down.

- If [italic deep_pink3 on grey15]none[/] no check is performed.
- [italic deep_pink3 on grey15]connection[/] requires only a connection to the backend to succeed.
- [italic deep_pink3 on grey15]http[/] and [italic deep_pink3 on grey15]http_body[/] rely on the backend serving HTTP, and that the response returned matches what is expected.

* `--check_attempts` - How many times to attempt a check before considering a backend to be down.

* `--check_body` - This value must be present in the response body of the check in order for it to pass. If this value is not present in the response body of a check request, the backend is considered to be down.

* `--check_interval` - How often, in seconds, to check that backends are up and serving requests.

Must be greater than [italic deep_pink3 on grey15]check_timeout[/].

* `--check_passive` - If true, any response from this backend with a [italic deep_pink3 on grey15]5xx[/] status code will be enough for it to be considered unhealthy and taken out of rotation.

* `--check_path` - The URL path to check on each backend. If the backend does not respond to this request it is considered to be down.

* `--check_timeout` - How long, in seconds, to wait for a check attempt before considering it failed.

Must be less than [italic deep_pink3 on grey15]check_interval[/].

* `--cipher_suite` - What ciphers to use for SSL connections served by this NodeBalancer.

- [italic deep_pink3 on grey15]legacy[/] is considered insecure and should only be used if necessary.

* `--id` - [b]Read-only[/] This config's unique ID.

* `--nodebalancer_id` - [b]Read-only[/] The ID for the NodeBalancer this config belongs to.

* `--nodes` - NodeBalancer Node request object including ID.

  * `--nodes.address` - The private IP Address where this backend can be reached. This [i]must[/] be a private IP address.

  * `--nodes.id` - The unique ID of the Node to update.

  * `--nodes.label` - The label for this node.  This is for display purposes only.

  * `--nodes.mode` - The mode this NodeBalancer should use when sending traffic to this backend.

- If set to [italic deep_pink3 on grey15]accept[/] this backend is accepting traffic.
- If set to [italic deep_pink3 on grey15]reject[/] this backend will not receive traffic.
- If set to [italic deep_pink3 on grey15]drain[/] this backend will not receive [i]new[/] traffic, but connections already pinned to it will continue to be routed to it.
- If set to [italic deep_pink3 on grey15]backup[/], this backend will only receive traffic if all [italic deep_pink3 on grey15]accept[/] nodes are down.

  * `--nodes.weight` - Used when picking a backend to serve a request and is not pinned to a single backend yet.  Nodes with a higher weight will receive more traffic.

* `--nodes_status` - [b]Read-only[/] A structure containing information about the health of the backends for this port.  This information is updated periodically as checks are performed against backends.

* `--port` - The port this Config is for. These values must be unique across configs on a single NodeBalancer (you can't have two configs for port 80, for example).  While some ports imply some protocols, no enforcement is done and you may configure your NodeBalancer however is useful to you. For example, while port 443 is generally used for HTTPS, you do not need SSL configured to have a NodeBalancer listening on port 443.

* `--protocol` - The protocol this port is configured to serve.

- The [italic deep_pink3 on grey15]http[/] and [italic deep_pink3 on grey15]tcp[/] protocols do not support [italic deep_pink3 on grey15]ssl_cert[/] and [italic deep_pink3 on grey15]ssl_key[/].

- The [italic deep_pink3 on grey15]https[/] protocol is mutually required with [italic deep_pink3 on grey15]ssl_cert[/] and [italic deep_pink3 on grey15]ssl_key[/].

Review our guide on [Available Protocols](https://www.linode.com/docs/products/networking/nodebalancers/guides/protocols/) for information on protocol features.

* `--proxy_protocol` - ProxyProtocol is a TCP extension that sends initial TCP connection information such as source/destination IPs and ports to backend devices. This information would be lost otherwise. Backend devices must be configured to work with ProxyProtocol if enabled.

- If omitted, or set to [italic deep_pink3 on grey15]none[/], the NodeBalancer doesn't send any auxiliary data over TCP connections. This is the default.
- If set to [italic deep_pink3 on grey15]v1[/], the human-readable header format (Version 1) is used. Requires [italic deep_pink3 on grey15]tcp[/] protocol.
- If set to [italic deep_pink3 on grey15]v2[/], the binary header format (Version 2) is used. Requires [italic deep_pink3 on grey15]tcp[/] protocol.

* `--ssl_cert` - 
The PEM-formatted public SSL certificate (or the combined PEM-formatted SSL certificate and Certificate Authority chain) that should be served on this NodeBalancerConfig's port.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI).

[Diffie-Hellman Parameters](https://www.linode.com/docs/products/networking/nodebalancers/guides/ssl-termination/#diffie-hellman-parameters) can be included in this value to enable forward secrecy.

The contents of this field will not be shown in any responses that display the NodeBalancerConfig. Instead, [italic deep_pink3 on grey15]<REDACTED>[/] will be printed where the field appears.

The read-only [italic deep_pink3 on grey15]ssl_commonname[/] and [italic deep_pink3 on grey15]ssl_fingerprint[/] fields in a NodeBalancerConfig response are automatically derived from your certificate. Please refer to these fields to verify that the appropriate certificate was assigned to your NodeBalancerConfig.

* `--ssl_commonname` - [b]Read-only[/] The read-only common name automatically derived from the SSL certificate assigned to this NodeBalancerConfig. Please refer to this field to verify that the appropriate certificate is assigned to your NodeBalancerConfig.

* `--ssl_fingerprint` - [b]Read-only[/] The read-only SHA1-encoded fingerprint automatically derived from the SSL certificate assigned to this NodeBalancerConfig. Please refer to this field to verify that the appropriate certificate is assigned to your NodeBalancerConfig.

* `--ssl_key` - The PEM-formatted private key for the SSL certificate set in the [italic deep_pink3 on grey15]ssl_cert[/] field.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI).

The contents of this field will not be shown in any responses that display
the NodeBalancerConfig. Instead, [italic deep_pink3 on grey15]<REDACTED>[/] will be printed where the field
appears.

The read-only [italic deep_pink3 on grey15]ssl_commonname[/] and [italic deep_pink3 on grey15]ssl_fingerprint[/] fields in a NodeBalancerConfig
response are automatically derived from your certificate. Please refer to these fields to
verify that the appropriate certificate was assigned to your NodeBalancerConfig.

* `--stickiness` - Controls how session stickiness is handled on this port.

- If set to [italic deep_pink3 on grey15]none[/] connections will always be assigned a backend based on the algorithm configured.
- If set to [italic deep_pink3 on grey15]table[/] sessions from the same remote address will be routed to the same backend.
- For HTTP or HTTPS clients, [italic deep_pink3 on grey15]http_cookie[/] allows sessions to be routed to the same backend based on a cookie set by the NodeBalancer.



