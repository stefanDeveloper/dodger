<h1 align="center">
  <br />
  
  ![dodger Logo](https://github.com/stefanDeveloper/dodger/assets/18898803/baa4278f-ef46-4227-a08c-cfb8445c17a4?raw=true)
</h1>
<h4 align="center">Be sure to :star: my configuration repo so you can keep up to date on any daily progress!</h4>
<div align="center">
  <h4>
    <a href="https://github.com/stefanDeveloper/dodger"><img src="https://img.shields.io/github/stars/stefanDeveloper/dodger.svg?style=for-the-badge"/></a>
    <a href="https://github.com/stefanDeveloper/dodger/commits/main"><img src="https://img.shields.io/github/last-commit/stefanDeveloper/dodger.svg?style=for-the-badge"/></a>
    <a href="https://github.com/stefanDeveloper/dodger/commits/main"><img src="https://img.shields.io/github/commit-activity/y/stefanDeveloper/dodger.svg?style=for-the-badge"/></a>
  </h4>
</div>

## Overview

This repository provides a complete Docker stack to easily set up your server with Modsecurity, CrowdSec, and Nextcloud.

## Supported Applications

* [Crowdsec](./Crowdsec/README.md) just the best firewall handler
* [Nextcloud](./Nextcloud/README.md) one of my favorite private clouds :heart:

## Getting Started

Just clone this repository and follow each guideline inside the corresponding application folder:

```sh
git clone https://github.com/stefanDeveloper/dodger.git
```

Deploying made simple by applying Ansible Playbooks including hardening, installs and more!

Create Python virtualenv and install requirements:

```bash
python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

Replace your IP address in the `inventory.yml` and run the provided Ansible playbook:

```bash
ansible-playbook dodger_deploy.yml
```

On an existing hypervisor, this also applies the enabled Nginx mTLS and
Collabora configuration, then deploys private WireGuard DAV when
`nextcloud_wireguard_dav_enabled` is set. Collabora includes the Nginx reload.
The main deployment runs the HAProxy pilot only while Nginx mTLS is disabled.
The focused playbooks below can still be run individually.

### Nextcloud client certificate pilot

The optional pilot serves `https://<nextcloud_domain>:8443` through HAProxy
and the existing Nginx/ModSecurity proxy. It uses the existing Let's Encrypt
certificate and requires a client certificate during the TLS handshake.
The regular HTTPS endpoint remains accessible under its existing policy.

1. Prepare a dedicated client CA and issue one client-auth certificate per
   device. Keep the CA signing key offline. Export each device identity as a
   password-protected PKCS#12 bundle for import into the desktop client or iOS.
2. In your private inventory, set `nextcloud_mtls_enabled: true` and
   `nextcloud_mtls_client_ca_src` to the local path of the **public** CA PEM.
   For certificate revocation, set `nextcloud_mtls_client_crl_src` to the
   local path of a current PEM CRL and redeploy after updating it.
3. Run `ansible-playbook nextcloud_mtls.yml`. For a LAN or internet pilot,
   set `nextcloud_mtls_bind_address` to the server interface address and
   allow or forward the pilot port as appropriate. By default it is bound
   to server loopback and can be reached through an SSH port forward.
4. From a pilot client, check that the first request below fails and the
   second returns Nextcloud status JSON. Repeat the negative check with an
   identity signed by a different CA.

   ```sh
   curl --fail-with-body https://nextcloud.example.de:8443/status.php
   curl --fail-with-body --cert-type P12 --cert device.p12 https://nextcloud.example.de:8443/status.php
   ```

Test sign-in and sync on macOS and Ubuntu, plus sign-in and upload in the
native iOS app. Check that login and WebDAV redirects retain the pilot port.
Nginx sees HAProxy as the source for pilot requests, so its client-IP logs
and IP-based rules see a shared address. To stop the pilot, run
`docker stop nextcloud-mtls` on the server. Disabling the inventory flag
skips pilot deployment.

### Require client certificates on public Nextcloud HTTPS

After testing the device identities, set `nextcloud_nginx_mtls_enabled: true`
in private inventory and run `ansible-playbook nextcloud_nginx_mtls.yml`.
The play uses the same public client CA and optional CRL as the pilot. It
validates the running Nginx configuration before reloading it. From an
external client, test the two pilot curl commands again with port `8443`
omitted. Expect the request without a certificate to receive an Nginx error
and the request with a valid identity to return Nextcloud status JSON.

The HAProxy pilot's upstream connection also reaches this virtual host, so
Nginx will reject pilot requests after cutover. Use the regular HTTPS URL
with the device certificate and stop the pilot when testing is complete.
To roll back, set `nextcloud_nginx_mtls_enabled: false` and rerun the same
playbook. Rerun it after updating the CRL to load the new revocations.

### Nextcloud Office with Collabora

Run `ansible-playbook nextcloud_collabora.yml` to deploy Collabora CODE on
the existing Docker proxy network and configure Nextcloud Office. The default
Collabora address is `172.18.0.12`; set `nextcloud_collabora_ipv4_address`
in inventory if that address is already in use. Set
`nextcloud_collabora_enabled: true` in inventory to retain the editor paths
when rerendering Nginx through the regular deployment.

The browser uses the existing HTTPS hostname and client certificate.
Nextcloud and Collabora use internal Docker addresses for discovery and
WOPI callbacks, and Nextcloud Office allows callbacks from the Collabora
address. The play checks discovery before reloading the public virtual host.

From a browser with the client certificate, open a document in Nextcloud
Files, edit and save it, then reopen it to confirm the change persisted.

### Private DAV over WireGuard

`nextcloud_wireguard_dav.yml` sets up WireGuard on the hypervisor and writes
separate client configurations for macOS, Ubuntu, and iOS under the
git-ignored `.nextcloud-wireguard/` directory on the controller. Each file
contains a private key. The server retains a root-only copy so reruns keep
the same device keys. The clients route only `10.77.0.1/32` through the VPN.

1. Forward UDP `51820` to the hypervisor. The WireGuard endpoint defaults
   to the public Nextcloud hostname. On Wi-Fi, that endpoint also requires
   UDP hairpin NAT or a local DNS override pointing it to the hypervisor.
2. Point the public DNS A record for `dav.mlandt.de` at the router's WAN
   address. Public TCP port 80 must reach the existing Nginx proxy from
   Let's Encrypt validation networks. If you set `geoip_shell_enabled: false`,
   the play turns off an existing geoip-shell installation before validation
   and leaves it disabled for unattended renewal. If you publish an AAAA record,
   make sure that IPv6 reachability works as well.
3. Set `nextcloud_wireguard_dav_username` and, for Zotero,
   `nextcloud_wireguard_dav_zotero_username` in inventory. Run
   `ansible-playbook nextcloud_wireguard_dav.yml`. It installs a challenge-only
   HTTP virtual host in public Nginx, obtains the certificate with Certbot's
   webroot plugin, and schedules renewal. Use `--skip-tags wireguard_dav_https`
   to generate the WireGuard configs before public DNS is ready.
4. Import the freshly generated WireGuard configs. They use the VPN's DNS
   resolver, which maps `dav.mlandt.de` to `10.77.0.1` and forwards other
   queries to the hypervisor's resolvers. On Ubuntu, if using `wg-quick`
   directly, install a resolvconf provider so it can apply the DNS setting.
5. On iOS, install the generated
   `Nextcloud-DAV.mobileconfig`, which uses the same profile identifiers as
   the Tailscale profile. Update Zotero's base URL on both computers to
   `https://dav.mlandt.de:8444/remote.php/dav/files/zotero_user/`.
   Keep the same Nextcloud app passwords and verify both workflows.

The DAV proxy binds to the WireGuard address on TCP `8444`. Use the existing public TCP 80 forward for HTTP-01 and the UDP 51820
forward for WireGuard. Keep TCP 8444 private. After all clients work over WireGuard, set
`nextcloud_wireguard_dav_enabled: true` in inventory for the main deployment.
From a LAN SSH connection, run `ansible-playbook remove_tailscale.yml` to
remove Tailscale and its old DAV proxy from the hypervisor.
