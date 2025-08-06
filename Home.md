# Cloudflared Secure VPS Setup - Technical Guide for Developers

## Overview
This script automates the setup of a Cloudflare-protected VPS with:
1. Cloudflare Tunnel (cloudflared) installation
2. Secure SSH access via Cloudflare Access with One-Time PIN (OTP)
3. Web application protection
4. Firewall lockdown

## Prerequisites
- Cloudflare account with Zone ID, Account ID, and API Token
- Linux VPS (supported distributions listed below)
- Root/sudo access

## Script Architecture

### 1. Initial Configuration
```bash
#!/bin/bash
set -e
```
- Shebang specifies bash interpreter
- `set -e` enables immediate exit on command failure

### 2. Default Configuration
```bash
TUNNEL_NAME="main-tunnel"
APP_HOSTNAME="app.example.com"
SSH_HOSTNAME="ssh.example.com"
ZONE_ID=""
ACCOUNT_ID=""
API_TOKEN=""
APPROVED_EMAILS=()
```
- Default values that can be overridden by CLI arguments
- Empty required fields will trigger validation if not provided

### 3. Argument Parsing
```bash
for arg in "$@"; do
  case $arg in
    --zoneid=*)
      ZONE_ID="${arg#*=}"
      ;;
    --accountid=*)
      ACCOUNT_ID="${arg#*=}"
      ;;
    --apitoken=*)
      API_TOKEN="${arg#*=}"
      ;;
    --apphost=*)
      APP_HOSTNAME="${arg#*=}"
      ;;
    --sshhost=*)
      SSH_HOSTNAME="${arg#*=}"
      ;;
    --emails=*)
      IFS=',' read -r -a APPROVED_EMAILS <<< "${arg#*=}"
      ;;
    *)
      echo "[!] Unknown option: $arg"
      exit 1
      ;;
  esac
done
```
- Processes command-line arguments using pattern matching
- Splits comma-separated emails into array

### 4. Validation
```bash
if [[ -z "$ZONE_ID" || -z "$ACCOUNT_ID" || -z "$API_TOKEN" || ${#APPROVED_EMAILS[@]} -eq 0 ]]; then
  echo "Usage: $0 --zoneid=ZONE --accountid=ACCOUNT --apitoken=TOKEN --apphost=HOST --sshhost=HOST --emails=email1,email2"
  exit 1
fi
```
- Ensures required parameters are provided
- Displays usage instructions if validation fails

### 5. Distribution Detection
```bash
if [ -f /etc/os-release ]; then
  . /etc/os-release
  DISTRO_NAME=$NAME
  DISTRO_VERSION=$VERSION_ID
else
  echo "[!] Cannot detect Linux distribution. Aborting."
  exit 1
fi
```
- Sources `/etc/os-release` for distribution info
- Sets variables for package manager selection

### 6. Package Manager Configuration
```bash
if [[ "$ID" == "ubuntu" || "$ID" == "debian" ]]; then
  UPDATE_CMD="sudo apt update && sudo apt upgrade -y"
  INSTALL_CMD="sudo apt install -y"
elif [[ "$ID" == "rhel" || "$ID" == "rocky" || "$ID" == "almalinux" ]]; then
  UPDATE_CMD="sudo dnf update -y"
  INSTALL_CMD="sudo dnf install -y"
...
```
- Defines package manager commands based on detected distribution
- Supports:
  - Debian/Ubuntu (apt)
  - RHEL/Rocky/AlmaLinux (dnf)
  - Fedora (dnf)
  - CentOS (yum)
  - Arch (pacman)
  - openSUSE (zypper)

### 7. System Preparation
```bash
echo "[+] Updating packages..."
eval "$UPDATE_CMD"
echo "[+] Installing dependencies..."
eval "$INSTALL_CMD" curl jq
```
- Updates system packages
- Installs required dependencies (curl, jq)

### 8. Cloudflared Installation
```bash
if [[ "$ID" == "ubuntu" || "$ID" == "debian" ]]; then
  curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
  sudo dpkg -i cloudflared.deb || sudo apt -f install -y
  rm cloudflared.deb
...
```
- Installs cloudflared using distribution-appropriate package
- Handles both .deb and .rpm packages
- Falls back to package manager if direct install fails

### 9. Tunnel Setup
```bash
cloudflared tunnel login
cloudflared tunnel create "$TUNNEL_NAME"
```
- Authenticates with Cloudflare
- Creates named tunnel

### 10. Configuration File
```bash
sudo tee $CONFIG_PATH > /dev/null <<EOF
tunnel: $TUNNEL_NAME
credentials-file: $CRED_FILE

ingress:
  - hostname: $APP_HOSTNAME
    service: http://localhost:8080
  - hostname: $SSH_HOSTNAME
    service: ssh://localhost:22
  - service: http_status:404
EOF
```
- Creates YAML config with:
  - Tunnel reference
  - Credentials file path
  - Ingress rules for web and SSH
  - Default 404 response

### 11. DNS Routing
```bash
cloudflared tunnel route dns "$TUNNEL_NAME" "$APP_HOSTNAME"
cloudflared tunnel route dns "$TUNNEL_NAME" "$SSH_HOSTNAME"
```
- Creates DNS records for specified hostnames

### 12. Service Installation
```bash
sudo cloudflared service install
sudo systemctl enable cloudflared --now
```
- Installs cloudflared as system service
- Enables and starts service

### 13. Firewall Configuration
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw disable
sudo ufw enable
```
- Blocks all incoming traffic by default
- Allows all outgoing traffic
- Restarts firewall to apply changes

### 14. Cloudflare Access Setup
```bash
ACCESS_APP=$(curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data "{\"name\":\"SSH Access\",\"domain\":\"$SSH_HOSTNAME\",\"type\":\"self_hosted\",\"session_duration\":\"1h\"}")
```
- Creates Cloudflare Access application via API
- Configures for SSH access

### 15. Access Policy
```bash
curl -s -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps/$APP_ID/policies" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data "{\"name\":\"Allow Approved SSH Users\",\"decision\":\"allow\",\"include\":[{\"email\":$EMAIL_JSON}],\"require\":[{\"otp\":{}}]}"
```
- Creates policy that:
  - Restricts access to approved emails
  - Requires OTP authentication
  - Allows access for 1 hour sessions

## Usage Instructions

1. Run the script with required parameters:
```bash
./setup.sh \
  --zoneid=your_zone_id \
  --accountid=your_account_id \
  --apitoken=your_api_token \
  --apphost=your.app.domain \
  --sshhost=your.ssh.domain \
  --emails=user1@example.com,user2@example.com
```

2. To connect via SSH:
```bash
cloudflared access ssh --hostname your.ssh.domain
```

## Error Handling
- Script exits immediately on any error (`set -e`)
- Validates required parameters before proceeding
- Checks for distribution support
- Verifies API responses

## Logging
- Progress messages with `[+]` prefix
- Error messages with `[!]` prefix
- Final summary output

## Security Considerations
- No ports need to be opened on the VPS
- All traffic routed through Cloudflare's network
- SSH access protected by:
  - Email verification
  - One-Time PIN (OTP)
  - Cloudflare's authentication infrastructure

## Supported Distributions
- Ubuntu/Debian
- RHEL/Rocky Linux/AlmaLinux
- Fedora
- CentOS
- Arch Linux
- openSUSE

This script provides a complete, secure setup for VPS infrastructure with minimal manual configuration required. The tunnel architecture ensures the VPS has no publicly exposed ports while maintaining secure access via Cloudflare's global network.