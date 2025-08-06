# Extended Technical Overview — `setup_cloudflared_vps_auto.sh` and Cloudflare API Integration

This document offers a comprehensive breakdown of the `setup_cloudflared_vps_auto.sh` script, focusing on its integration with `cloudflared` and the Cloudflare API. It is intended for students majoring in computer science, cybersecurity, or network engineering who possess a foundational understanding of Linux administration, API development, and secure networking principles.

---

## 1. Understanding `cloudflared`

`cloudflared` is a command-line client that creates a secure, outbound-only tunnel from your VPS to Cloudflare’s edge network. Instead of listening for incoming connections on public IP addresses, the tunnel connects to Cloudflare over HTTPS, enabling a reverse communication path. This significantly reduces the exposed attack surface.

In this script, `cloudflared` is:

* Installed automatically, using package management appropriate for the detected Linux distribution.
* Authenticated with your Cloudflare account.
* Configured to manage a named tunnel and bind it to specific services.
* Enabled as a persistent service managed by `systemd`.

Once established, the tunnel uses WebSockets over TLS to maintain a reliable link. This allows bidirectional communication between the end-user and your VPS without exposing direct inbound network routes.

---

## 2. Cloudflare API Usage

The Cloudflare v4 API is used to automate the setup that normally requires manual dashboard configuration. Every request uses token-based authentication with the header:

```
Authorization: Bearer <API_TOKEN>
```

**Key API Interactions:**

1. **DNS Record Management**

   * **Endpoint:** `POST /zones/:zone_id/dns_records`
   * **Function:** Creates CNAME records linking your chosen subdomains to the tunnel UUID endpoint.

2. **Access Application Creation**

   * **Endpoint:** `POST /accounts/:account_id/access/apps`
   * **Function:** Defines an application in Cloudflare Zero Trust for SSH access.

3. **Access Policy Setup**

   * **Endpoint:** `POST /accounts/:account_id/access/apps/:app_id/policies`
   * **Function:** Establishes rules restricting SSH access to specified email addresses and requiring One-Time PIN authentication.

API responses return JSON, parsed by `jq` to extract relevant IDs and confirm success.

---

## 3. Tunnel Creation Process

The script runs:

```bash
cloudflared tunnel create "$TUNNEL_NAME"
```

This command:

* Registers the tunnel with Cloudflare.
* Generates a unique UUID.
* Saves tunnel credentials locally at `~/.cloudflared/<UUID>.json`.

This UUID becomes the core reference for DNS, configuration files, and persistent service settings.

---

## 4. Tunnel Configuration (`config.yml`)

The `/etc/cloudflared/config.yml` file specifies the routing logic. Example:

```yaml
ingress:
  - hostname: app.example.com
    service: http://localhost:8080
  - hostname: ssh.example.com
    service: ssh://localhost:22
  - service: http_status:404
```

Any requests to `ssh.example.com` are securely forwarded to the local SSH daemon, without exposing TCP port 22 to the public.

---

## 5. Automating DNS Records

An example automated request:

```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "CNAME",
    "name": "ssh.example.com",
    "content": "'$TUNNEL_UUID'.cfargotunnel.com",
    "proxied": true
  }'
```

Setting `proxied` to `true` forces all traffic to pass through Cloudflare’s proxy layer.

---

## 6. Creating an Access Application

This step links your tunnel’s hostname to a Cloudflare Access application:

```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "name": "SSH Access",
    "domain": "ssh.example.com",
    "session_duration": "1h"
  }'
```

The returned `app_id` is critical for defining access policies. The script sets the `session_duration` for the Access application to a fixed value of 1 hour (`1h`). If users want to customize this duration, they can modify it later via the Cloudflare Access Control dashboard for the respective domain. This provides flexibility to adjust session lifetimes according to organizational security policies or user convenience.

For managing session duration and other application settings, visit:
[https://dash.cloudflare.com/?to=/\:account\_id/access/applications](https://dash.cloudflare.com/?to=/:account_id/access/applications)
(replace `$ACCOUNT_ID` with your actual Cloudflare account ID).

---

## 7. Enforcing Access Policies

A policy can look like:

```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps/$APP_ID/policies" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "name": "Allow Approved SSH Users",
    "decision": "allow",
    "include": [{"email": ["user@example.com"]}],
    "require": [{"otp": true}]
  }'
```

Only listed email addresses can log in, and every login requires OTP verification.

---

## 8. Persistent Service Setup

The script generates a `systemd` unit to:

* Start `cloudflared` after network initialization.
* Automatically restart after failure.
* Run in the background without user intervention.

---

## 9. Firewall Rules

The firewall (`ufw`) is configured to:

* Deny all inbound traffic from external IP addresses.
* Allow outbound traffic for system updates and tunnel operations.
* Permit only localhost access for SSH, so it can be accessed via the tunnel but never directly.

---

## 10. CLI Arguments

The script supports CLI parameters:

* `--zoneid` — Cloudflare Zone ID
* `--accountid` — Cloudflare Account ID
* `--apitoken` — Cloudflare API token

**Example:**

```bash
./setup_cloudflared_vps_auto.sh --zoneid=abcd1234 --accountid=efgh5678 --apitoken=cfapitoken
```

If omitted, default values inside the script are used.

---

## 11. Full Process Summary

1. **Detect Operating System and Select Package Manager**
   The script begins by reading system files such as `/etc/os-release` to identify the Linux distribution running on the VPS. This is crucial because different distributions use different package managers and commands for installing software. For example, Debian/Ubuntu use `apt`, Fedora/RHEL use `dnf` or `yum`, openSUSE uses `zypper`, and Arch uses `pacman`. Correctly detecting the OS ensures that the script executes the appropriate installation commands for `cloudflared` and other dependencies.
2. \*\*Install Required Dependencies and \*\*
   Once the OS is detected, the script updates the system’s package lists and installs essential tools such as `curl` (for making HTTP requests), `jq` (for parsing JSON responses from the Cloudflare API), and `cloudflared` itself. This ensures that the server has all necessary components to establish the Cloudflare tunnel and interact with the API.
3. **Authenticate with Cloudflare**
   Using the provided API token, the script authenticates all API calls to Cloudflare’s infrastructure. This token is passed as a Bearer token in HTTP headers, allowing the script to securely create DNS records, tunnels, and access policies programmatically without manual intervention.
4. **Create a Tunnel and Save Credentials**
   The script runs `cloudflared tunnel create` with a specified tunnel name, which registers a new Cloudflare tunnel. This process generates a unique UUID and a credentials JSON file stored on the VPS (commonly in `~/.cloudflared`). These credentials authenticate the VPS with Cloudflare’s edge network, allowing persistent, secure tunneling.
5. **Generate a Routing Configuration File**
   The script writes or updates the YAML configuration file (usually at `/etc/cloudflared/config.yml`). This file defines ingress rules that map public hostnames to local backend services such as HTTP servers or the SSH daemon. For example, it routes requests to `ssh.example.com` through the tunnel to `localhost:22` (SSH), ensuring all SSH traffic flows securely through Cloudflare.
6. **Create DNS Records for Application and SSH Endpoints**
   Leveraging Cloudflare’s API, the script programmatically creates DNS CNAME records for the application hostname and the SSH hostname. These records point to the tunnel’s UUID-based address (e.g., `<UUID>.cfargotunnel.com`), ensuring that DNS resolution routes traffic only via Cloudflare’s proxy layer, not directly to the VPS IP.
7. **Configure and Enable Persistent Service**
   A `systemd` service file is created and enabled to manage the `cloudflared` daemon. This ensures the tunnel service starts automatically on boot, maintains persistent connectivity, and restarts automatically if it fails, providing high availability and reliability.
8. **Apply Strict Firewall Restrictions**
   The script configures firewall rules (commonly via `ufw` or native `iptables`) to deny all inbound traffic except localhost. This blocks any direct incoming connections on all ports, including SSH, preventing exposure of the VPS IP. The only allowed access path is through the Cloudflare tunnel.
9. **Create a Cloudflare Access Application**
   The script uses the API to create a Zero Trust application in Cloudflare Access specifically for SSH access. This application acts as a gateway for SSH connections, integrating identity-based access control.
10. **Enforce OTP-Enabled Allowlist Policies**
    Access policies are applied that restrict login to specific approved email addresses. Additionally, these policies require One-Time PIN (OTP) verification, adding a strong second factor to user authentication. This means only verified users who complete OTP authentication can access the SSH service via the tunnel.
11. **Provide Final Connection Instructions**
    After setup, the script prints clear instructions for users to install `cloudflared` on their local machines and connect through the secure tunnel. This includes command examples like `cloudflared access ssh --hostname ssh.example.com` and guidance on OTP login.

---

### Final Result

With all these steps, your VPS is secured behind Cloudflare’s network, with no open public ports and all traffic forced through a verified, encrypted tunnel. Access is controlled by robust identity verification and OTP authentication, drastically reducing attack surfaces and improving operational security.
