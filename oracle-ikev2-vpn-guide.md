# Self-Hosted Free IKEv2 VPN on Oracle Cloud (Linux Guide)

A complete reference of everything we set up to run a free IKEv2 VPN on **Oracle Cloud Always Free** and connect from **Linux** (Arch Linux / NetworkManager + strongSwan).

> [!TIP]
> Replace `<SERVER_IP>` with your VM's public IP (currently `141.148.240.76`) and `~/.ssh/oracle.key` with your SSH private key path.

---

## Daily Usage Commands (Connect / Disconnect)

```bash
# Connect to the VPN
nmcli connection up "Oracle-IKEv2"

# Disconnect from the VPN
nmcli connection down "Oracle-IKEv2"

# Check if the VPN is currently active
nmcli connection show --active

# Verify your public IP address
curl ifconfig.me
```

You can also toggle **Oracle-IKEv2** on/off anytime from your desktop environment's network tray icon.

---

## Part 1: Create an Always Free Ubuntu VM on Oracle Cloud

> [!IMPORTANT]
> Stay on the default **Free Tier** (do **not** click Upgrade to Pay-As-You-Go) and only pick options labeled **Always Free-eligible**.

1. Go to **☰ → Compute → Instances → Create Instance**.
2. **Name:** `ikev2-vpn` (or any name).
3. **Image and shape:**
   - **Image:** Canonical Ubuntu 24.04 (or 22.04) — *Always Free-eligible*.
   - **Shape:** `VM.Standard.E2.1.Micro` (AMD, 1/8 OCPU, 1 GB RAM) — *Always Free-eligible*.
   - **Advanced options:** Keep **On-demand capacity** selected; leave everything else default.
4. **Security:** Leave **Shielded instance** off.
5. **Networking:**
   - **Primary network:** Select **Create new virtual cloud network**.
   - **Subnet:** Select **Create new public subnet**.
   - **Private IPv4:** Leave on **Automatically assign private IPv4 address**.
   - **Add SSH keys:** Select **Generate a key pair for me** → click **Download private key** and save it as `~/.ssh/oracle.key`.
6. **Storage:** Leave the default boot volume (~47 GB, Always Free-eligible).
7. Click **Create** and wait until status is **Running**.

### If No Public IPv4 Address Was Assigned Automatically
1. Open your instance → **Networking** tab.
2. Scroll to **Attached VNICs** → click the primary VNIC name.
3. Open **IPv4 Addresses** → click **`⋮`** next to your private IP (`10.0.0.x`) → **Edit**.
4. Select **Ephemeral public IP** (free) → click **Update**.
5. Copy the new **Public IPv4 address**.

---

## Part 2: Open IKEv2 Ports (`UDP 500` & `UDP 4500`) in Oracle Cloud

1. On your instance's **Networking** tab, click the blue **Subnet** link.
2. Click **Default Security List for ...** → **Ingress Rules** → **Add Ingress Rules**.
3. Add **two** rules (use **+ Another Ingress Rule**):

| Rule | Stateless | Source Type | Source CIDR | IP Protocol | Source Port Range | Destination Port Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Off | CIDR | `0.0.0.0/0` | **UDP** | *(leave blank)* | `500` |
| 2 | Off | CIDR | `0.0.0.0/0` | **UDP** | *(leave blank)* | `4500` |

4. Click **Add Ingress Rules** to save.

---

## Part 3: Install the IKEv2 Server on the Oracle VM

1. Fix key permissions and SSH into the VM from your Linux PC:
   ```bash
   chmod 600 ~/.ssh/oracle.key
   ssh -i ~/.ssh/oracle.key ubuntu@<SERVER_IP>
   ```
2. Run the [hwdsl2/setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) installer (installs Libreswan, configures `iptables`, and generates `/home/ubuntu/vpnclient.p12`):
   ```bash
   wget https://get.vpnsetup.net -O vpn.sh
   sudo sh vpn.sh
   ```
3. *(Recommended)* Disable legacy L2TP/PSK mode and keep **IKEv2-only** (note: must run with **`bash`**, not `sh`):
   ```bash
   wget https://get.vpnsetup.net/ikev2only -O ikev2.sh
   sudo bash ikev2.sh
   ```
   Choose option **`1` (Enable IKEv2-only mode)**, then exit SSH:
   ```bash
   exit
   ```

---

## Part 4: Configure Your Linux PC (Client Setup)

Run all commands below on your **local Linux machine**.

### 1. Download `vpnclient.p12` from the Server
```bash
scp -i ~/.ssh/oracle.key ubuntu@<SERVER_IP>:~/vpnclient.p12 ~/vpnclient.p12
```

### 2. Extract the Certificates
Store them under `/etc/ipsec.d/oracle-vpn/` to avoid permission or AppArmor issues. *(If `openssl` reports an unsupported algorithm error, add `-legacy` right after `pkcs12`.)*
```bash
sudo mkdir -p /etc/ipsec.d/oracle-vpn
sudo openssl pkcs12 -in ~/vpnclient.p12 -passin pass: -cacerts -nokeys -out /etc/ipsec.d/oracle-vpn/ca.cer
sudo openssl pkcs12 -in ~/vpnclient.p12 -passin pass: -clcerts -nokeys -out /etc/ipsec.d/oracle-vpn/client.cer
sudo openssl pkcs12 -in ~/vpnclient.p12 -passin pass: -nocerts -nodes -out /etc/ipsec.d/oracle-vpn/client.key
sudo chmod 600 /etc/ipsec.d/oracle-vpn/client.key
```

### 3. Install the NetworkManager strongSwan Plugin
- **Arch / Manjaro / EndeavourOS / CachyOS:**
  ```bash
  sudo pacman -S strongswan networkmanager-strongswan
  ```
- **Ubuntu / Debian / Mint:**
  ```bash
  sudo apt update && sudo apt install -y network-manager-strongswan strongswan libcharon-extra-plugins
  ```
- **Fedora:**
  ```bash
  sudo dnf install -y NetworkManager-strongswan NetworkManager-strongswan-gnome strongswan
  ```

Restart NetworkManager:
```bash
sudo systemctl restart NetworkManager
```

### 4. Create the VPN Profile & Connect
```bash
nmcli connection add type vpn ifname -- vpn-type strongswan \
  connection.id "Oracle-IKEv2" \
  vpn.data "address = <SERVER_IP>, certificate = /etc/ipsec.d/oracle-vpn/ca.cer, encap = no, ipcomp = no, method = key, proposal = no, usercert = /etc/ipsec.d/oracle-vpn/client.cer, userkey = /etc/ipsec.d/oracle-vpn/client.key, virtual = yes"

nmcli connection up "Oracle-IKEv2"
```

### 5. Remove the Profile (If You Ever Need to Recreate It)
```bash
nmcli connection delete "Oracle-IKEv2"
```

---

## Managing Additional Devices (Phone, Windows, Other Linux PCs)

The server already generated profiles in `/home/ubuntu/` on the VM:
- `vpnclient.p12` — Linux & Windows
- `vpnclient.sswan` — Android (strongSwan app)
- `vpnclient.mobileconfig` — iOS & macOS

To create a separate client profile for another device (so both can connect at the same time), SSH into the VM and run:
```bash
sudo ikev2.sh
```

---

## Troubleshooting & Notes

- **Check client logs (local PC):**
  ```bash
  sudo journalctl -u NetworkManager -n 40 --no-pager
  ```
- **Check server firewall & IKEv2 status (via SSH):**
  ```bash
  ssh -i ~/.ssh/oracle.key ubuntu@<SERVER_IP> "sudo iptables -L INPUT -n -v && sudo ipsec status"
  ```
- **Connection times out on `IKE_SA_INIT`:** Double-check Oracle's Security List ingress rules (`UDP 500` and `UDP 4500`, Source Port Range left blank).
- **Oracle Free Tier idle policy:** On Free Tier, Oracle may reclaim instances if CPU and network usage stay under 20% for 7 consecutive days. If your VM is ever stopped/reclaimed, just repeat Parts 1–4.
