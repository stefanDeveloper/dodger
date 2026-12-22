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
Collabora configuration, then deploys private DAV when
`nextcloud_tailnet_dav_username` is set. Collabora includes the Nginx reload.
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

### Private Contacts and Calendar sync over Tailscale

The play installs Tailscale on Debian or Ubuntu if needed. If the hypervisor
is not enrolled yet, run `sudo tailscale up` there and approve the sign-in
link before rerunning the play. Install Tailscale on the iPhone, join the same
tailnet, and enable MagicDNS and HTTPS certificates in the tailnet's DNS settings.

Set `nextcloud_tailnet_dav_username` to your Nextcloud login in your private
inventory, then run `ansible-playbook nextcloud_tailnet_dav.yml`. It discovers
the hypervisor's Tailscale DNS name and uses Tailscale Serve on port 8444.
The DAV proxy binds to host loopback. The public Nextcloud endpoint continues
to require client certificates.

The play generates `Nextcloud-DAV.mobileconfig` on your Ansible controller.
With Tailscale connected on the iPhone, send the profile via AirDrop, open
it, and install it from Settings. The profile configures Apple Contacts and
Calendar. Enter a Nextcloud app password when iOS asks. You can create one
under Nextcloud's personal Security settings. Keep the existing accounts
until you have confirmed the new ones can sync, then remove the old account
entries to avoid showing duplicate contacts or calendars.

Verify both a contact edit and a calendar event reach Nextcloud, and test
with Tailscale disconnected to confirm the private endpoint is unreachable.
To disable the endpoint, run `sudo tailscale serve --https=8444 off` on the
hypervisor, using your configured port if you changed it.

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
