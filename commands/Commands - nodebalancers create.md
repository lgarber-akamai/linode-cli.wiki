# linode-cli nodebalancers create (Create a NodeBalancer)



Creates a NodeBalancer in the requested Region

API Documentation: https://techdocs.akamai.com/linode-api/reference/post-node-balancer

## Samples

```shell
linode-cli nodebalancers create \
  --region us-east \
  --label balancer12345 \
  --client_conn_throttle 0
```





## Arguments

* `--client_conn_throttle` - Throttle connections per second.  Set to 0 (zero) to disable throttling.

* `--configs` - A request object representing a NodeBalancer Config, including Nodes.

  * `--configs.algorithm` - What algorithm this NodeBalancer should use for routing traffic to backends.

  * `--configs.check` - The type of check to perform against backends to ensure they are serving requests. This is used to determine if backends are up or down.

- If [italic deep_pink3 on grey15]none[/] no check is performed.
- [italic deep_pink3 on grey15]connection[/] requires only a connection to the backend to succeed.
- [italic deep_pink3 on grey15]http[/] and [italic deep_pink3 on grey15]http_body[/] rely on the backend serving HTTP, and that the response returned matches what is expected.

  * `--configs.check_attempts` - How many times to attempt a check before considering a backend to be down.

  * `--configs.check_body` - This value must be present in the response body of the check in order for it to pass. If this value is not present in the response body of a check request, the backend is considered to be down.

  * `--configs.check_interval` - How often, in seconds, to check that backends are up and serving requests.

Must be greater than [italic deep_pink3 on grey15]check_timeout[/].

  * `--configs.check_passive` - If true, any response from this backend with a [italic deep_pink3 on grey15]5xx[/] status code will be enough for it to be considered unhealthy and taken out of rotation.

  * `--configs.check_path` - The URL path to check on each backend. If the backend does not respond to this request it is considered to be down.

  * `--configs.check_timeout` - How long, in seconds, to wait for a check attempt before considering it failed.

Must be less than [italic deep_pink3 on grey15]check_interval[/].

  * `--configs.cipher_suite` - What ciphers to use for SSL connections served by this NodeBalancer.

- [italic deep_pink3 on grey15]legacy[/] is considered insecure and should only be used if necessary.

  * `--configs.nodes` - A NodeBalancerNode represents a single backend serving requests for a single port of a NodeBalancer.  Nodes are specific to NodeBalancer Configs, and serve traffic over their private IP.  If the same Linode is serving traffic for more than one port on the same NodeBalancer, one NodeBalancer Node is required for each config (port) it should serve requests on.  For example, if you have four backends, and each should response to both HTTP and HTTPS requests, you will need two NodeBalancerConfigs (port 80 and port 443) and four backends each - one for each of the Linodes serving requests for that port.

    * `--configs.nodes.address` - The private IP Address where this backend can be reached. This [i]must[/] be a private IP address.

    * `--configs.nodes.config_id` - [b]Read-only[/] The NodeBalancer Config ID that this Node belongs to.

    * `--configs.nodes.id` - [b]Read-only[/] This node's unique ID.

    * `--configs.nodes.label` - The label for this node.  This is for display purposes only.

    * `--configs.nodes.mode` - The mode this NodeBalancer should use when sending traffic to this backend.

- If set to [italic deep_pink3 on grey15]accept[/] this backend is accepting traffic.
- If set to [italic deep_pink3 on grey15]reject[/] this backend will not receive traffic.
- If set to [italic deep_pink3 on grey15]drain[/] this backend will not receive [i]new[/] traffic, but connections already pinned to it will continue to be routed to it.
- If set to [italic deep_pink3 on grey15]backup[/], this backend will only receive traffic if all [italic deep_pink3 on grey15]accept[/] nodes are down.

    * `--configs.nodes.nodebalancer_id` - [b]Read-only[/] The NodeBalancer ID that this Node belongs to.

    * `--configs.nodes.status` - [b]Read-only[/] The current status of this node, based on the configured checks of its NodeBalancer Config.

    * `--configs.nodes.weight` - Used when picking a backend to serve a request and is not pinned to a single backend yet.  Nodes with a higher weight will receive more traffic.

  * `--configs.port` - The port this Config is for. These values must be unique across configs on a single NodeBalancer (you can't have two configs for port 80, for example).  While some ports imply some protocols, no enforcement is done and you may configure your NodeBalancer however is useful to you. For example, while port 443 is generally used for HTTPS, you do not need SSL configured to have a NodeBalancer listening on port 443.

  * `--configs.protocol` - The protocol this port is configured to serve.

- The [italic deep_pink3 on grey15]http[/] and [italic deep_pink3 on grey15]tcp[/] protocols do not support [italic deep_pink3 on grey15]ssl_cert[/] and [italic deep_pink3 on grey15]ssl_key[/].

- The [italic deep_pink3 on grey15]https[/] protocol is mutually required with [italic deep_pink3 on grey15]ssl_cert[/] and [italic deep_pink3 on grey15]ssl_key[/].

Review our guide on [Available Protocols](https://www.linode.com/docs/products/networking/nodebalancers/guides/protocols/) for information on protocol features.

  * `--configs.proxy_protocol` - ProxyProtocol is a TCP extension that sends initial TCP connection information such as source/destination IPs and ports to backend devices. This information would be lost otherwise. Backend devices must be configured to work with ProxyProtocol if enabled.

- If omitted, or set to [italic deep_pink3 on grey15]none[/], the NodeBalancer doesn't send any auxiliary data over TCP connections. This is the default.
- If set to [italic deep_pink3 on grey15]v1[/], the human-readable header format (Version 1) is used. Requires [italic deep_pink3 on grey15]tcp[/] protocol.
- If set to [italic deep_pink3 on grey15]v2[/], the binary header format (Version 2) is used. Requires [italic deep_pink3 on grey15]tcp[/] protocol.

  * `--configs.ssl_cert` - 
The PEM-formatted public SSL certificate (or the combined PEM-formatted SSL certificate and Certificate Authority chain) that should be served on this NodeBalancerConfig's port.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI).

[Diffie-Hellman Parameters](https://www.linode.com/docs/products/networking/nodebalancers/guides/ssl-termination/#diffie-hellman-parameters) can be included in this value to enable forward secrecy.

The contents of this field will not be shown in any responses that display the NodeBalancerConfig. Instead, [italic deep_pink3 on grey15]<REDACTED>[/] will be printed where the field appears.

The read-only [italic deep_pink3 on grey15]ssl_commonname[/] and [italic deep_pink3 on grey15]ssl_fingerprint[/] fields in a NodeBalancerConfig response are automatically derived from your certificate. Please refer to these fields to verify that the appropriate certificate was assigned to your NodeBalancerConfig.

  * `--configs.ssl_key` - The PEM-formatted private key for the SSL certificate set in the [italic deep_pink3 on grey15]ssl_cert[/] field.

Line breaks must be represented as [italic deep_pink3 on grey15]\n[/] in the string for requests (but not when using the Linode CLI).

The contents of this field will not be shown in any responses that display
the NodeBalancerConfig. Instead, [italic deep_pink3 on grey15]<REDACTED>[/] will be printed where the field
appears.

The read-only [italic deep_pink3 on grey15]ssl_commonname[/] and [italic deep_pink3 on grey15]ssl_fingerprint[/] fields in a NodeBalancerConfig
response are automatically derived from your certificate. Please refer to these fields to
verify that the appropriate certificate was assigned to your NodeBalancerConfig.

  * `--configs.stickiness` - Controls how session stickiness is handled on this port.

- If set to [italic deep_pink3 on grey15]none[/] connections will always be assigned a backend based on the algorithm configured.
- If set to [italic deep_pink3 on grey15]table[/] sessions from the same remote address will be routed to the same backend.
- For HTTP or HTTPS clients, [italic deep_pink3 on grey15]http_cookie[/] allows sessions to be routed to the same backend based on a cookie set by the NodeBalancer.

* `--firewall_id` - The ID of the Firewall to assign to the NodeBalancer.

- Only one NodeBalancer can be assigned to a Firewall at a time.
- Firewalls only apply to inbound TCP traffic to NodeBalancers.

* `--label` - [b]Filterable[/] This NodeBalancer's label. These must be unique on your Account.

* `--region` - The ID of the Region to create this NodeBalancer in.

* `--tags` - An array of Tags applied to this object. Tags are for organizational purposes only.



