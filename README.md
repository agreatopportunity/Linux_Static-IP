Yes — you are currently on **Wi-Fi**, not Ethernet.

Your active Wi-Fi interface is:

```bash
wlo1
```

Your current Wi-Fi IP is:

```bash
192.168.1.207/24
```

Your Ethernet is disconnected:

```bash
enp2s0 = NO-CARRIER / DOWN
```

---

# Temporary Static IP on Wi-Fi

This lasts until reboot, reconnect, or NetworkManager resets it.

## 1. Pick a temporary IP

Use something likely unused, for example:

```bash
192.168.1.50
```

Do **not** use:

* `192.168.1.1` — router
* `192.168.1.207` — your current IP
* anything another device is using

Check first:

```bash
ping 192.168.1.50
```

If no replies, it is probably available.

---

## 2. Apply temporary static IP

```bash
sudo ip addr flush dev wlo1
sudo ip addr add 192.168.1.50/24 dev wlo1
sudo ip route add default via 192.168.1.1
```

Set DNS temporarily:

```bash
sudo resolvectl dns wlo1 1.1.1.1 8.8.8.8
sudo resolvectl domain wlo1 "~."
```

Verify:

```bash
ip a show wlo1
ip route
ping 192.168.1.1
ping 8.8.8.8
```

---

# Undo Temporary Static IP

Go back to DHCP:

```bash
sudo ip addr flush dev wlo1
sudo dhclient wlo1
```

Or restart NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

Verify:

```bash
ip a show wlo1
```

You should get a dynamic IP again.

---

# Permanent Static IP on Wi-Fi

Use NetworkManager. This is cleaner than editing raw config.

## 1. Find your Wi-Fi connection name

```bash
nmcli connection show
```

Look for the active Wi-Fi connection under `wlo1`.

---

## 2. Set permanent static IP

Replace `YOUR_WIFI_NAME` with the actual connection name:

```bash
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.addresses 192.168.1.50/24
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.gateway 192.168.1.1
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.method manual
```

Restart the connection:

```bash
sudo nmcli connection down "YOUR_WIFI_NAME"
sudo nmcli connection up "YOUR_WIFI_NAME"
```

Verify:

```bash
ip a show wlo1
ip route
```

---

# Undo Permanent Static IP

Set it back to DHCP:

```bash
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.method auto
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.addresses ""
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.gateway ""
sudo nmcli connection modify "YOUR_WIFI_NAME" ipv4.dns ""
sudo nmcli connection down "YOUR_WIFI_NAME"
sudo nmcli connection up "YOUR_WIFI_NAME"
```

---

For the **Netgear TFTP recovery**, though, don’t use Wi-Fi. Use `enp2s0` Ethernet and set **that** temporarily to `192.168.1.10/24` once the cable is plugged in.
