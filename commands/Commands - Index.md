# Linode CLI Command Reference

This page outlines all valid commands for the Linode CLI.


<details>

<summary>account</summary>


* [cancel](./Commands%20-%20account%20cancel) - Cancels an active Linode account

* [client-create](./Commands%20-%20account%20client-create) - Creates an OAuth Client, which can be used to allow users (using their Linode account) to log in to your own application, and optionally grant your application some amount of access to their Linodes or other entities

* [client-delete](./Commands%20-%20account%20client-delete) - Deletes an OAuth Client registered with Linode

* [client-reset-secret](./Commands%20-%20account%20client-reset-secret) - Resets the OAuth Client secret for a client you own, and returns the OAuth Client with the plaintext secret

* [client-update](./Commands%20-%20account%20client-update) - Update information about an OAuth Client on your Account

* [client-view](./Commands%20-%20account%20client-view) - Returns information about a single OAuth client

* [clients-list](./Commands%20-%20account%20clients-list) - Returns a paginated list of OAuth Clients registered to your Account

* [enable-managed](./Commands%20-%20account%20enable-managed) - Enables Linode Managed for the entire account and sends a welcome email to the account's associated email address

* [get-account-availability](./Commands%20-%20account%20get-account-availability) - View the available services for your account in a specific region

* [get-availability](./Commands%20-%20account%20get-availability) - Returns a paginated list of the services available to you, for all Linode regions

* [invoice-items](./Commands%20-%20account%20invoice-items) - Returns a paginated list of Invoice items

* [invoice-view](./Commands%20-%20account%20invoice-view) - Returns a single Invoice object

* [invoices-list](./Commands%20-%20account%20invoices-list) - Returns a paginated list of Invoices against your Account

* [login-view](./Commands%20-%20account%20login-view) - Returns a Login object that displays information about a successful login

* [logins-list](./Commands%20-%20account%20logins-list) - Returns a collection of successful logins for all users on the account during the last 90 days

* [maintenance-list](./Commands%20-%20account%20maintenance-list) - Returns a collection of Maintenance objects for any entity a user has permissions to view

* [notifications-list](./Commands%20-%20account%20notifications-list) - Returns a collection of Notification objects representing important, often time-sensitive items related to your Account

* [payment-create](./Commands%20-%20account%20payment-create) - Makes a Payment to your Account

* [payment-view](./Commands%20-%20account%20payment-view) - Returns information about a specific Payment

* [payments-list](./Commands%20-%20account%20payments-list) - Returns a paginated list of Payments made on this Account

* [promo-add](./Commands%20-%20account%20promo-add) - Adds an expiring Promo Credit to your account

* [settings](./Commands%20-%20account%20settings) - Returns information related to your Account settings: Managed service subscription, Longview subscription, and network helper

* [settings-update](./Commands%20-%20account%20settings-update) - Updates your account settings

* [transfer](./Commands%20-%20account%20transfer) - Returns a Transfer object showing your network utilization, in GB, for the current month

* [update](./Commands%20-%20account%20update) - Updates contact and billing information related to your account

* [view](./Commands%20-%20account%20view) - Returns the contact and billing information related to your Account


</details>

<details>

<summary>betas</summary>


* [enroll](./Commands%20-%20betas%20enroll) - Enroll your Account in an active Beta Program

* [enrolled](./Commands%20-%20betas%20enrolled) - Display all enrolled Beta Programs for your Account

* [enrolled-view](./Commands%20-%20betas%20enrolled-view) - Display an enrolled Beta Program for your Account

* [list](./Commands%20-%20betas%20list) - Display all active Beta Programs

* [view](./Commands%20-%20betas%20view) - Display information about a Beta Program


</details>

<details>

<summary>child-account</summary>


* [create](./Commands%20-%20child-account%20create) - Create a short-lived bearer token for a parent user on a child account, using the `euuid` of that child account

* [list](./Commands%20-%20child-account%20list) - Returns a paginated list of basic information for the child accounts that exist for your parent account

* [view](./Commands%20-%20child-account%20view) - View a specific child account based on its `euuid`


</details>

<details>

<summary>databases</summary>


* [engine-view](./Commands%20-%20databases%20engine-view) - __This operation is currently only available for customers who already have an active Managed Database

* [engines](./Commands%20-%20databases%20engines) - __This operation is currently only available for customers who already have an active Managed Database

* [list](./Commands%20-%20databases%20list) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-backup-delete](./Commands%20-%20databases%20mysql-backup-delete) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-backup-restore](./Commands%20-%20databases%20mysql-backup-restore) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-backup-snapshot](./Commands%20-%20databases%20mysql-backup-snapshot) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-backup-view](./Commands%20-%20databases%20mysql-backup-view) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-backups-list](./Commands%20-%20databases%20mysql-backups-list) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-create](./Commands%20-%20databases%20mysql-create) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-creds-reset](./Commands%20-%20databases%20mysql-creds-reset) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-creds-view](./Commands%20-%20databases%20mysql-creds-view) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-delete](./Commands%20-%20databases%20mysql-delete) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-list](./Commands%20-%20databases%20mysql-list) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-patch](./Commands%20-%20databases%20mysql-patch) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-ssl-cert](./Commands%20-%20databases%20mysql-ssl-cert) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-update](./Commands%20-%20databases%20mysql-update) - __This operation is currently only available for customers who already have an active Managed Database

* [mysql-view](./Commands%20-%20databases%20mysql-view) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-backup-delete](./Commands%20-%20databases%20postgresql-backup-delete) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-backup-restore](./Commands%20-%20databases%20postgresql-backup-restore) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-backup-snapshot](./Commands%20-%20databases%20postgresql-backup-snapshot) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-backup-view](./Commands%20-%20databases%20postgresql-backup-view) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-backups-list](./Commands%20-%20databases%20postgresql-backups-list) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-create](./Commands%20-%20databases%20postgresql-create) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-creds-reset](./Commands%20-%20databases%20postgresql-creds-reset) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-creds-view](./Commands%20-%20databases%20postgresql-creds-view) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-delete](./Commands%20-%20databases%20postgresql-delete) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-list](./Commands%20-%20databases%20postgresql-list) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-patch](./Commands%20-%20databases%20postgresql-patch) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-ssl-cert](./Commands%20-%20databases%20postgresql-ssl-cert) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-update](./Commands%20-%20databases%20postgresql-update) - __This operation is currently only available for customers who already have an active Managed Database

* [postgresql-view](./Commands%20-%20databases%20postgresql-view) - __This operation is currently only available for customers who already have an active Managed Database

* [type-view](./Commands%20-%20databases%20type-view) - __This operation is currently only available for customers who already have an active Managed Database

* [types](./Commands%20-%20databases%20types) - __This operation is currently only available for customers who already have an active Managed Database


</details>

<details>

<summary>default</summary>


* [ip-list](./Commands%20-%20default%20ip-list) - Returns a paginated list of all VPC IP addresses and address ranges on your account


</details>

<details>

<summary>domains</summary>


* [clone](./Commands%20-%20domains%20clone) - Clones a Domain and all associated DNS records from a Domain that is registered in Linode's DNS manager

* [create](./Commands%20-%20domains%20create) - Adds a new Domain to Linode's DNS Manager

* [delete](./Commands%20-%20domains%20delete) - Deletes a Domain from Linode's DNS Manager

* [import](./Commands%20-%20domains%20import) - Imports a domain zone from a remote nameserver

* [list](./Commands%20-%20domains%20list) - This is a collection of Domains that you have registered in Linode's DNS Manager

* [records-create](./Commands%20-%20domains%20records-create) - Adds a new Domain Record to the zonefile this Domain represents

* [records-delete](./Commands%20-%20domains%20records-delete) - Deletes a Record on this Domain

* [records-list](./Commands%20-%20domains%20records-list) - Returns a paginated list of Records configured on a Domain in Linode's DNS Manager

* [records-update](./Commands%20-%20domains%20records-update) - Updates a single Record on this Domain

* [records-view](./Commands%20-%20domains%20records-view) - View a single Record on this Domain

* [update](./Commands%20-%20domains%20update) - Update information about a Domain in Linode's DNS Manager

* [view](./Commands%20-%20domains%20view) - This is a single Domain that you have registered in Linode's DNS Manager

* [zone-file](./Commands%20-%20domains%20zone-file) - Returns the zone file for the last rendered zone for the specified domain


</details>

<details>

<summary>events</summary>


* [list](./Commands%20-%20events%20list) - Returns a collection of Event objects representing actions taken on your Account from the last 90 days

* [mark-read](./Commands%20-%20events%20mark-read) - Marks a single Event as read

* [mark-seen](./Commands%20-%20events%20mark-seen) - Marks all Events up to and including this Event by ID as seen

* [view](./Commands%20-%20events%20view) - Returns a single Event object


</details>

<details>

<summary>firewalls</summary>


* [create](./Commands%20-%20firewalls%20create) - Creates a Firewall to filter network traffic

* [delete](./Commands%20-%20firewalls%20delete) - Delete a Firewall resource by its ID

* [device-create](./Commands%20-%20firewalls%20device-create) - Creates a Firewall Device, which assigns a Firewall to a service (referred to as the Device's `entity`) and applies the Firewall's Rules to the device

* [device-delete](./Commands%20-%20firewalls%20device-delete) - Removes a Firewall Device, which removes a Firewall from the service it was assigned to by the Device

* [device-view](./Commands%20-%20firewalls%20device-view) - Returns information for a Firewall Device, which assigns a Firewall to a service (referred to as the Device's `entity`)

* [devices-list](./Commands%20-%20firewalls%20devices-list) - Returns a paginated list of a Firewall's Devices

* [list](./Commands%20-%20firewalls%20list) - Returns a paginated list of accessible Firewalls

* [rules-list](./Commands%20-%20firewalls%20rules-list) - Returns the inbound and outbound Rules for a Firewall

* [rules-update](./Commands%20-%20firewalls%20rules-update) - Updates the inbound and outbound Rules for a Firewall

* [update](./Commands%20-%20firewalls%20update) - Updates information for a Firewall

* [view](./Commands%20-%20firewalls%20view) - Get a specific Firewall resource by its ID


</details>

<details>

<summary>images</summary>


* [create](./Commands%20-%20images%20create) - Captures a private, gold-master image from a Linode disk

* [delete](./Commands%20-%20images%20delete) - Deletes a private image you have permission to `read_write`

* [list](./Commands%20-%20images%20list) - Returns a paginated list of images

* [replicate](./Commands%20-%20images%20replicate) - Target an existing image and replicate it to another compute region

* [update](./Commands%20-%20images%20update) - Updates a private image that you have permission to `read_write`

* [upload](./Commands%20-%20images%20upload) - Creates a new private image instance and returns a URL as the `upload_to` object in the response

* [view](./Commands%20-%20images%20view) - Get information about a single image


</details>

<details>

<summary>kernels</summary>


* [list](./Commands%20-%20kernels%20list) - Lists available Kernels

* [view](./Commands%20-%20kernels%20view) - Returns information about a single Kernel


</details>

<details>

<summary>linodes</summary>


* [backup-restore](./Commands%20-%20linodes%20backup-restore) - Restores a Linode's Backup to the specified Linode

* [backup-view](./Commands%20-%20linodes%20backup-view) - Returns information about a Backup

* [backups-cancel](./Commands%20-%20linodes%20backups-cancel) - Cancels the Backup service on the given Linode

* [backups-enable](./Commands%20-%20linodes%20backups-enable) - Enables backups for the specified Linode

* [backups-list](./Commands%20-%20linodes%20backups-list) - Returns information about this Linode's available backups

* [boot](./Commands%20-%20linodes%20boot) - Boots a Linode you have permission to modify

* [clone](./Commands%20-%20linodes%20clone) - You can clone your Linode's existing Disks or Configuration profiles to another Linode on your Account

* [config-create](./Commands%20-%20linodes%20config-create) - Adds a new Configuration profile to a Linode

* [config-delete](./Commands%20-%20linodes%20config-delete) - Deletes the specified Configuration profile from the specified Linode

* [config-interface-add](./Commands%20-%20linodes%20config-interface-add) - Creates and appends a single Interface to the end of the `interfaces` array for an existing Configuration Profile

* [config-interface-delete](./Commands%20-%20linodes%20config-interface-delete) - Deletes an Interface from the Configuration Profile

* [config-interface-update](./Commands%20-%20linodes%20config-interface-update) - Updates a `vpc` or `public` purpose Interface for this Configuration Profile

* [config-interface-view](./Commands%20-%20linodes%20config-interface-view) - Returns a single Configuration Profile Interface

* [config-interfaces-list](./Commands%20-%20linodes%20config-interfaces-list) - Returns an ordered array of all Interfaces associated with this Configuration Profile

* [config-interfaces-order](./Commands%20-%20linodes%20config-interfaces-order) - Reorders the existing Interfaces of a Configuration Profile

* [config-update](./Commands%20-%20linodes%20config-update) - Updates a Configuration profile

* [config-view](./Commands%20-%20linodes%20config-view) - Returns information about a specific Configuration profile

* [configs-list](./Commands%20-%20linodes%20configs-list) - Lists Configuration profiles associated with a Linode

* [create](./Commands%20-%20linodes%20create) - Creates a Linode Instance on your Account

* [delete](./Commands%20-%20linodes%20delete) - Deletes a Linode you have permission to `read_write`

* [disk-clone](./Commands%20-%20linodes%20disk-clone) - Copies a disk, byte-for-byte, into a new Disk belonging to the same Linode

* [disk-create](./Commands%20-%20linodes%20disk-create) - Adds a new Disk to a Linode

* [disk-delete](./Commands%20-%20linodes%20disk-delete) - Deletes a Disk you have permission to `read_write`

* [disk-reset-password](./Commands%20-%20linodes%20disk-reset-password) - Resets the password of a Disk you have permission to `read_write`

* [disk-resize](./Commands%20-%20linodes%20disk-resize) - Resizes a Disk you have permission to `read_write`

* [disk-update](./Commands%20-%20linodes%20disk-update) - Updates a Disk that you have permission to `read_write`

* [disk-view](./Commands%20-%20linodes%20disk-view) - View Disk information for a Disk associated with this Linode

* [disks-list](./Commands%20-%20linodes%20disks-list) - View Disk information for Disks associated with this Linode

* [firewalls-list](./Commands%20-%20linodes%20firewalls-list) - View Firewall information for Firewalls assigned to this Linode

* [ip-add](./Commands%20-%20linodes%20ip-add) - Allocates a public or private IPv4 address to a Linode

* [ip-delete](./Commands%20-%20linodes%20ip-delete) - Deletes a public or private IPv4 address associated with this Linode

* [ip-update](./Commands%20-%20linodes%20ip-update) - Updates the reverse DNS (RDNS) for a Linode's IP Address

* [ip-view](./Commands%20-%20linodes%20ip-view) - View information about the specified IP address associated with the specified Linode

* [ips-list](./Commands%20-%20linodes%20ips-list) - Returns networking information for a single Linode

* [linode-reset-password](./Commands%20-%20linodes%20linode-reset-password) - Resets the root password for this Linode

* [list](./Commands%20-%20linodes%20list) - Returns a paginated list of Linodes you have permission to view

* [migrate](./Commands%20-%20linodes%20migrate) - Initiate a pending host migration that has been scheduled by Linode or initiate a cross data center (DC) migration

* [nodebalancers](./Commands%20-%20linodes%20nodebalancers) - Returns a list of NodeBalancers that are assigned to this Linode and readable by the requesting User

* [reboot](./Commands%20-%20linodes%20reboot) - Reboots a Linode you have permission to modify

* [rebuild](./Commands%20-%20linodes%20rebuild) - Rebuilds a Linode you have the `read_write` permission to modify

* [rescue](./Commands%20-%20linodes%20rescue) - Rescue Mode is a safe environment for performing many system recovery and disk management tasks

* [resize](./Commands%20-%20linodes%20resize) - Resizes a Linode you have the `read_write` permission to a different Type

* [shutdown](./Commands%20-%20linodes%20shutdown) - Shuts down a Linode you have permission to modify

* [snapshot](./Commands%20-%20linodes%20snapshot) - Creates a snapshot backup of a Linode

* [transfer-view](./Commands%20-%20linodes%20transfer-view) - Returns a Linode's network transfer pool statistics for the current month

* [type-view](./Commands%20-%20linodes%20type-view) - Returns information about a specific Linode Type, including pricing and specifications

* [types](./Commands%20-%20linodes%20types) - Returns collection of Linode Types, including pricing and specifications for each Type

* [update](./Commands%20-%20linodes%20update) - Updates a Linode that you have permission to `read_write`

* [upgrade](./Commands%20-%20linodes%20upgrade) - Linodes created with now-deprecated Types are entitled to a free upgrade to the next generation

* [view](./Commands%20-%20linodes%20view) - Get a specific Linode by ID

* [volumes](./Commands%20-%20linodes%20volumes) - View Block Storage Volumes attached to this Linode


</details>

<details>

<summary>lke</summary>


* [api-endpoints-list](./Commands%20-%20lke%20api-endpoints-list) - List the Kubernetes API server endpoints for this cluster

* [cluster-create](./Commands%20-%20lke%20cluster-create) - Creates a Kubernetes cluster

* [cluster-dashboard-url](./Commands%20-%20lke%20cluster-dashboard-url) - Get a [Kubernetes Dashboard](https://github

* [cluster-delete](./Commands%20-%20lke%20cluster-delete) - Deletes a Cluster you have permission to `read_write`

* [cluster-nodes-recycle](./Commands%20-%20lke%20cluster-nodes-recycle) - Recycles all nodes in all pools of a designated Kubernetes Cluster

* [cluster-update](./Commands%20-%20lke%20cluster-update) - Updates a Kubernetes cluster

* [cluster-view](./Commands%20-%20lke%20cluster-view) - Get a specific Cluster by ID

* [clusters-list](./Commands%20-%20lke%20clusters-list) - Lists current Kubernetes clusters available on your account

* [kubeconfig-delete](./Commands%20-%20lke%20kubeconfig-delete) - Delete and regenerate the Kubeconfig file for a Cluster

* [kubeconfig-view](./Commands%20-%20lke%20kubeconfig-view) - Get the Kubeconfig file for a Cluster

* [node-delete](./Commands%20-%20lke%20node-delete) - Deletes a specific Node from a Node Pool

* [node-recycle](./Commands%20-%20lke%20node-recycle) - Recycles an individual Node in the designated Kubernetes Cluster

* [node-view](./Commands%20-%20lke%20node-view) - Returns the values for a specified node object

* [pool-create](./Commands%20-%20lke%20pool-create) - Creates a new Node Pool for the designated Kubernetes cluster

* [pool-delete](./Commands%20-%20lke%20pool-delete) - Delete a specific Node Pool from a Kubernetes cluster

* [pool-recycle](./Commands%20-%20lke%20pool-recycle) - Recycles a Node Pool for the designated Kubernetes Cluster

* [pool-update](./Commands%20-%20lke%20pool-update) - Updates a node pool's count, labels and taints, and autoscaler configuration

* [pool-view](./Commands%20-%20lke%20pool-view) - Get a specific Node Pool by ID

* [pools-list](./Commands%20-%20lke%20pools-list) - Returns all active Node Pools on a Kubernetes cluster

* [regenerate](./Commands%20-%20lke%20regenerate) - Regenerate the Kubeconfig file and/or the service account token for a Cluster

* [service-token-delete](./Commands%20-%20lke%20service-token-delete) - Delete and regenerate the service account token for a Cluster

* [version-view](./Commands%20-%20lke%20version-view) - View a Kubernetes version available for deployment to a Kubernetes cluster

* [versions-list](./Commands%20-%20lke%20versions-list) - List the Kubernetes versions available for deployment to a Kubernetes cluster


</details>

<details>

<summary>longview</summary>


* [create](./Commands%20-%20longview%20create) - Creates a Longview Client

* [delete](./Commands%20-%20longview%20delete) - Deletes a Longview Client from your Account

* [list](./Commands%20-%20longview%20list) - Returns a paginated list of Longview Clients you have access to

* [plan-update](./Commands%20-%20longview%20plan-update) - Update your Longview plan to that of the given subscription ID

* [plan-view](./Commands%20-%20longview%20plan-view) - Get the details of your current Longview plan

* [subscription-view](./Commands%20-%20longview%20subscription-view) - Get the Longview plan details as a single `LongviewSubscription` object for the provided subscription ID

* [subscriptions-list](./Commands%20-%20longview%20subscriptions-list) - Returns a paginated list of available Longview Subscriptions

* [update](./Commands%20-%20longview%20update) - Updates a Longview Client

* [view](./Commands%20-%20longview%20view) - Returns a single Longview Client you can access


</details>

<details>

<summary>managed</summary>


* [contact-create](./Commands%20-%20managed%20contact-create) - Creates a Managed Contact

* [contact-delete](./Commands%20-%20managed%20contact-delete) - Deletes a Managed Contact

* [contact-update](./Commands%20-%20managed%20contact-update) - Updates information about a Managed Contact

* [contact-view](./Commands%20-%20managed%20contact-view) - Returns a single Managed Contact

* [contacts-list](./Commands%20-%20managed%20contacts-list) - Returns a paginated list of Managed Contacts on your Account

* [credential-create](./Commands%20-%20managed%20credential-create) - Creates a Managed Credential

* [credential-revoke](./Commands%20-%20managed%20credential-revoke) - Deletes a Managed Credential

* [credential-sshkey-view](./Commands%20-%20managed%20credential-sshkey-view) - Returns the unique SSH public key assigned to your Linode account's Managed service

* [credential-update](./Commands%20-%20managed%20credential-update) - Updates the label of a Managed Credential

* [credential-update-username-password](./Commands%20-%20managed%20credential-update-username-password) - Updates the username and password for a Managed Credential

* [credential-view](./Commands%20-%20managed%20credential-view) - Returns a single Managed Credential

* [credentials-list](./Commands%20-%20managed%20credentials-list) - Returns a paginated list of Managed Credentials on your Account

* [issue-view](./Commands%20-%20managed%20issue-view) - Returns a single Issue that is impacting or did impact one of your Managed Services

* [issues-list](./Commands%20-%20managed%20issues-list) - Returns a paginated list of recent and ongoing issues detected on your Managed Services

* [linode-setting-update](./Commands%20-%20managed%20linode-setting-update) - Updates a single Linode's Managed settings

* [linode-setting-view](./Commands%20-%20managed%20linode-setting-view) - Returns a single Linode's Managed settings

* [linode-settings-list](./Commands%20-%20managed%20linode-settings-list) - Returns a paginated list of Managed Settings for your Linodes

* [service-create](./Commands%20-%20managed%20service-create) - Creates a Managed Service

* [service-delete](./Commands%20-%20managed%20service-delete) - Deletes a Managed Service

* [service-disable](./Commands%20-%20managed%20service-disable) - Temporarily disables monitoring of a Managed Service

* [service-enable](./Commands%20-%20managed%20service-enable) - Enables monitoring of a Managed Service

* [service-update](./Commands%20-%20managed%20service-update) - Updates information about a Managed Service

* [service-view](./Commands%20-%20managed%20service-view) - Returns information about a single Managed Service on your Account

* [services-list](./Commands%20-%20managed%20services-list) - Returns a paginated list of Managed Services on your Account

* [stats-list](./Commands%20-%20managed%20stats-list) - Returns a list of Managed Stats on your Account in the form of x and y data points


</details>

<details>

<summary>networking</summary>


* [ip-add](./Commands%20-%20networking%20ip-add) - Allocates a new IPv4 Address on your Account

* [ip-assign](./Commands%20-%20networking%20ip-assign) - Assign multiple IPv4 addresses and/or IPv6 ranges to multiple Linodes in one Region

* [ip-share](./Commands%20-%20networking%20ip-share) - Configure shared IPs

* [ip-update](./Commands%20-%20networking%20ip-update) - Sets RDNS on an IP Address

* [ip-view](./Commands%20-%20networking%20ip-view) - Returns information about a single IP Address on your Account

* [ips-list](./Commands%20-%20networking%20ips-list) - Returns a paginated list of IP addresses on your account, excluding private addresses

* [post-assign-ipv4s](./Commands%20-%20networking%20post-assign-ipv4s) - This operation is equivalent to [Assign IP addresses](https://techdocs

* [post-share-ipv4s](./Commands%20-%20networking%20post-share-ipv4s) - This operation is equivalent to [Share IP addresses](https://techdocs

* [v6-pools](./Commands%20-%20networking%20v6-pools) - Displays the IPv6 pools on your Account

* [v6-range-create](./Commands%20-%20networking%20v6-range-create) - Creates an IPv6 Range and assigns it based on the provided Linode or route target IPv6 SLAAC address

* [v6-range-delete](./Commands%20-%20networking%20v6-range-delete) - Removes this IPv6 range from your account and disconnects the range from any assigned Linodes

* [v6-range-view](./Commands%20-%20networking%20v6-range-view) - View IPv6 range information

* [v6-ranges](./Commands%20-%20networking%20v6-ranges) - Displays the IPv6 ranges on your Account


</details>

<details>

<summary>nodebalancers</summary>


* [config-create](./Commands%20-%20nodebalancers%20config-create) - Creates a NodeBalancer Config, which allows the NodeBalancer to accept traffic on a new port

* [config-delete](./Commands%20-%20nodebalancers%20config-delete) - Deletes the Config for a port of this NodeBalancer

* [config-rebuild](./Commands%20-%20nodebalancers%20config-rebuild) - Rebuilds a NodeBalancer Config and its Nodes that you have permission to modify

* [config-update](./Commands%20-%20nodebalancers%20config-update) - Updates the configuration for a single port on a NodeBalancer

* [config-view](./Commands%20-%20nodebalancers%20config-view) - Returns configuration information for a single port of this NodeBalancer

* [configs-list](./Commands%20-%20nodebalancers%20configs-list) - Returns a paginated list of NodeBalancer Configs associated with this NodeBalancer

* [create](./Commands%20-%20nodebalancers%20create) - Creates a NodeBalancer in the requested Region

* [delete](./Commands%20-%20nodebalancers%20delete) - Deletes a NodeBalancer

* [firewalls](./Commands%20-%20nodebalancers%20firewalls) - View information for Firewalls assigned to this NodeBalancer

* [list](./Commands%20-%20nodebalancers%20list) - Returns a paginated list of NodeBalancers you have access to

* [node-create](./Commands%20-%20nodebalancers%20node-create) - Creates a NodeBalancer Node, a backend that can accept traffic for this NodeBalancer Config

* [node-delete](./Commands%20-%20nodebalancers%20node-delete) - Deletes a Node from this Config

* [node-update](./Commands%20-%20nodebalancers%20node-update) - Updates information about a Node, a backend for this NodeBalancer's configured port

* [node-view](./Commands%20-%20nodebalancers%20node-view) - Returns information about a single Node, a backend for this NodeBalancer's configured port

* [nodes-list](./Commands%20-%20nodebalancers%20nodes-list) - Returns a paginated list of NodeBalancer nodes associated with this Config

* [update](./Commands%20-%20nodebalancers%20update) - Updates information about a NodeBalancer you can access

* [view](./Commands%20-%20nodebalancers%20view) - Returns a single NodeBalancer you can access


</details>

<details>

<summary>object-storage</summary>


* [cancel](./Commands%20-%20object-storage%20cancel) - Cancel Object Storage on an Account

* [clusters-list](./Commands%20-%20object-storage%20clusters-list) - Returns a paginated list of available Object Storage legacy clusters

* [clusters-view](./Commands%20-%20object-storage%20clusters-view) - __Deprecated__ Returns a single Object Storage cluster

* [keys-create](./Commands%20-%20object-storage%20keys-create) - Provisions a new Object Storage key for authenticating to the Object Storage S3 API

* [keys-delete](./Commands%20-%20object-storage%20keys-delete) - Revokes an Object Storage Key

* [keys-list](./Commands%20-%20object-storage%20keys-list) - Returns a paginated list of Object Storage keys for authenticating to the Object Storage S3 API

* [keys-update](./Commands%20-%20object-storage%20keys-update) - Updates an Object Storage key on your account

* [keys-view](./Commands%20-%20object-storage%20keys-view) - Returns a single Object Storage key provisioned for your account

* [ssl-delete](./Commands%20-%20object-storage%20ssl-delete) - Deletes this Object Storage bucket's user uploaded TLS/SSL certificate and private key

* [ssl-upload](./Commands%20-%20object-storage%20ssl-upload) - Upload a TLS/SSL certificate and private key to be served when you visit your Object Storage bucket via HTTPS

* [ssl-view](./Commands%20-%20object-storage%20ssl-view) - Returns a boolean value indicating if this bucket has a corresponding TLS/SSL certificate that was uploaded by an Account user


</details>

<details>

<summary>payment-methods</summary>


* [add](./Commands%20-%20payment-methods%20add) - Adds a Payment Method to your Account with the option to set it as the default method

* [default](./Commands%20-%20payment-methods%20default) - Make the specified Payment Method the default method for automatically processing payments

* [delete](./Commands%20-%20payment-methods%20delete) - Deactivate the specified Payment Method

* [list](./Commands%20-%20payment-methods%20list) - Returns a paginated list of Payment Methods for this Account

* [view](./Commands%20-%20payment-methods%20view) - View the details of the specified Payment Method


</details>

<details>

<summary>phone</summary>


* [delete](./Commands%20-%20phone%20delete) - Delete the verified phone number for the User making this request

* [sms-code-send](./Commands%20-%20phone%20sms-code-send) - Send a one-time verification code via SMS message to the submitted phone number

* [verify](./Commands%20-%20phone%20verify) - Verify a phone number by confirming the one-time code received via SMS message after running the [Send a phone number verification code](https://techdocs


</details>

<details>

<summary>placement</summary>


* [assign-linode](./Commands%20-%20placement%20assign-linode) - Add one or more compute instances to your placement group

* [group-create](./Commands%20-%20placement%20group-create) - Creates a placement group on your account

* [group-delete](./Commands%20-%20placement%20group-delete) - Deletes a placement group you have permission to `read_write`

* [group-update](./Commands%20-%20placement%20group-update) - Change the `label` for a specific placement group

* [group-view](./Commands%20-%20placement%20group-view) - View a specific placement group by ID

* [groups-list](./Commands%20-%20placement%20groups-list) - Returns a paginated list of placement groups you have permission to view

* [unassign-linode](./Commands%20-%20placement%20unassign-linode) - Remove one or more compute instances from your placement group


</details>

<details>

<summary>profile</summary>


* [app-delete](./Commands%20-%20profile%20app-delete) - Expires this app token

* [app-view](./Commands%20-%20profile%20app-view) - Returns information about a single app you've authorized to access your Account

* [apps-list](./Commands%20-%20profile%20apps-list) - This is a collection of OAuth apps that you've given access to your Account, and includes the level of access granted

* [device-revoke](./Commands%20-%20profile%20device-revoke) - Revoke an active TrustedDevice for your User

* [device-view](./Commands%20-%20profile%20device-view) - Returns a single active TrustedDevice for your User

* [devices-list](./Commands%20-%20profile%20devices-list) - Returns a paginated list of active TrustedDevices for your User

* [login-view](./Commands%20-%20profile%20login-view) - Returns a login object displaying information about a successful account login from this user

* [logins-list](./Commands%20-%20profile%20logins-list) - Returns a collection of successful account logins from this user during the last 90 days

* [tfa-confirm](./Commands%20-%20profile%20tfa-confirm) - Confirms that you can successfully generate Two Factor codes and enables TFA on your Account

* [tfa-disable](./Commands%20-%20profile%20tfa-disable) - Disables Two Factor Authentication for your User

* [tfa-enable](./Commands%20-%20profile%20tfa-enable) - Generates a Two Factor secret for your User

* [token-create](./Commands%20-%20profile%20token-create) - Creates a Personal Access Token for your User

* [token-delete](./Commands%20-%20profile%20token-delete) - Revokes a Personal Access Token

* [token-update](./Commands%20-%20profile%20token-update) - Updates a Personal Access Token

* [token-view](./Commands%20-%20profile%20token-view) - Returns a single Personal Access Token

* [tokens-list](./Commands%20-%20profile%20tokens-list) - Returns a paginated list of Personal Access Tokens currently active for your User

* [update](./Commands%20-%20profile%20update) - Update information in your Profile

* [view](./Commands%20-%20profile%20view) - Returns information about the current User


</details>

<details>

<summary>regions</summary>


* [list](./Commands%20-%20regions%20list) - Lists the Regions available for Linode services

* [list-avail](./Commands%20-%20regions%20list-avail) - Returns availability data for all Regions

* [view](./Commands%20-%20regions%20view) - Returns a single Region

* [view-avail](./Commands%20-%20regions%20view-avail) - Returns availability data for a single Region


</details>

<details>

<summary>security-questions</summary>


* [list](./Commands%20-%20security-questions%20list) - Returns a collection of security questions and their responses, if any, for your User Profile


</details>

<details>

<summary>service-transfers</summary>


* [accept](./Commands%20-%20service-transfers%20accept) - Accept a Service Transfer for the provided token to receive the services included in the transfer to your account

* [cancel](./Commands%20-%20service-transfers%20cancel) - Cancels the Service Transfer for the provided token

* [create](./Commands%20-%20service-transfers%20create) - Creates a transfer request for the specified services

* [list](./Commands%20-%20service-transfers%20list) - Returns a collection of all created and accepted Service Transfers for this account, regardless of the user that created or accepted the transfer

* [view](./Commands%20-%20service-transfers%20view) - Returns the details of the Service Transfer for the provided token


</details>

<details>

<summary>sshkeys</summary>


* [create](./Commands%20-%20sshkeys%20create) - Adds an SSH Key to your Account profile

* [delete](./Commands%20-%20sshkeys%20delete) - Deletes an SSH Key you have access to

* [list](./Commands%20-%20sshkeys%20list) - Returns a collection of SSH Keys you've added to your Profile

* [update](./Commands%20-%20sshkeys%20update) - Updates an SSH Key that you have permission to `read_write`

* [view](./Commands%20-%20sshkeys%20view) - Returns a single SSH Key object identified by `id` that you have access to view


</details>

<details>

<summary>stackscripts</summary>


* [create](./Commands%20-%20stackscripts%20create) - Creates a StackScript in your Account

* [delete](./Commands%20-%20stackscripts%20delete) - Deletes a private StackScript you have permission to `read_write`

* [list](./Commands%20-%20stackscripts%20list) - If the request is not authenticated, only public StackScripts are returned

* [update](./Commands%20-%20stackscripts%20update) - Updates a StackScript

* [view](./Commands%20-%20stackscripts%20view) - Returns all of the information about a specified StackScript, including the contents of the script


</details>

<details>

<summary>tags</summary>


* [create](./Commands%20-%20tags%20create) - Creates a new Tag and optionally tags requested objects with it immediately

* [delete](./Commands%20-%20tags%20delete) - Remove a Tag from all objects and delete it

* [list](./Commands%20-%20tags%20list) - Tags are User-defined labels attached to objects in your Account, such as Linodes


</details>

<details>

<summary>tickets</summary>


* [close](./Commands%20-%20tickets%20close) - Closes a Support Ticket you have access to modify

* [create](./Commands%20-%20tickets%20create) - Open a Support Ticket

* [list](./Commands%20-%20tickets%20list) - Returns a collection of Support Tickets on your Account

* [replies](./Commands%20-%20tickets%20replies) - Returns a collection of replies to a Support Ticket on your Account

* [reply](./Commands%20-%20tickets%20reply) - Adds a reply to an existing Support Ticket

* [view](./Commands%20-%20tickets%20view) - Returns a Support Ticket under your Account


</details>

<details>

<summary>users</summary>


* [create](./Commands%20-%20users%20create) - Creates a user on your account

* [delete](./Commands%20-%20users%20delete) - Deletes a user

* [list](./Commands%20-%20users%20list) - Returns a paginated list of all users on your account

* [update](./Commands%20-%20users%20update) - Update information about a user on your account, including its restricted status

* [view](./Commands%20-%20users%20view) - Returns information about a single user on your account


</details>

<details>

<summary>vlans</summary>


* [list](./Commands%20-%20vlans%20list) - Returns a list of all Virtual Local Area Networks (VLANs) on your Account


</details>

<details>

<summary>volumes</summary>


* [attach](./Commands%20-%20volumes%20attach) - Attaches a Volume on your Account to an existing Linode on your Account

* [clone](./Commands%20-%20volumes%20clone) - Creates a Volume on your Account

* [create](./Commands%20-%20volumes%20create) - Creates a Volume on your Account

* [delete](./Commands%20-%20volumes%20delete) - Deletes a Volume you have permission to `read_write`

* [detach](./Commands%20-%20volumes%20detach) - Detaches a Volume on your Account from a Linode on your Account

* [list](./Commands%20-%20volumes%20list) - Returns a paginated list of Volumes you have permission to view

* [resize](./Commands%20-%20volumes%20resize) - Resize an existing Volume on your Account

* [update](./Commands%20-%20volumes%20update) - Updates a Volume that you have permission to `read_write`

* [view](./Commands%20-%20volumes%20view) - Get information about a single Volume


</details>

<details>

<summary>vpcs</summary>


* [create](./Commands%20-%20vpcs%20create) - Create a new VPC and optionally associated VPC Subnets

* [delete](./Commands%20-%20vpcs%20delete) - Delete a single VPC and all of its Subnets

* [list](./Commands%20-%20vpcs%20list) - Display all VPCs on your account

* [subnet-create](./Commands%20-%20vpcs%20subnet-create) - Create a VPC Subnet

* [subnet-delete](./Commands%20-%20vpcs%20subnet-delete) - Delete a single VPC Subnet

* [subnet-update](./Commands%20-%20vpcs%20subnet-update) - Update a VPC Subnet

* [subnet-view](./Commands%20-%20vpcs%20subnet-view) - Get information about a single VPC Subnet

* [subnets-list](./Commands%20-%20vpcs%20subnets-list) - Get information about all VPC Subnets associated with a VPC

* [update](./Commands%20-%20vpcs%20update) - Update an existing VPC

* [view](./Commands%20-%20vpcs%20view) - Get information about a single VPC


</details>
