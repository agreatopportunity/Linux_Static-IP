Yes — **`ip a` is step one**. Here’s the clean full tutorial.

# Ubuntu: Identify Network Device + Current IP + Set Temporary/Permanent Static IP

## 1. Show all network devices

```bash
ip a
```

Look for names like:

```bash
wlo1        # Wi-Fi
wlp0s20f3   # Wi-Fi
enp2s0      # Ethernet
eth0        # Ethernet
enx...      # USB Ethernet adapter
docker0     # Docker bridge, ignore
br-...      # Docker bridge, ignore
lo          # loopback, ignore
```

From your machine:

```bash
wlo1 = Wi-Fi
enp2s0 = Ethernet
```

## 2. Determine which device is active

```bash
ip -br a
```

Example output:

```bash
lo        UNKNOWN 127.0.0.1/8
enp2s0    DOWN
wlo1      UP 192.168.1.207/24
```

That means:

```bash
wlo1 = active Wi-Fi
192.168.1.207 = current IP
enp2s0 = Ethernet disconnected
```

## 3. Check the default internet route

```bash
ip route
```

Look for:

```bash
default via 192.168.1.1 dev wlo1
```

That tells you:

```bash
Router/Gateway = 192.168.1.1
Active device = wlo1
```

## 4. Confirm with NetworkManager

```bash
nmcli device status
```

Example:

```bash
DEVICE   TYPE      STATE       CONNECTION
wlo1     wifi      connected   MyWiFi
enp2s0   ethernet  unavailable --
```

Then show active connection names:

```bash
nmcli connection show --active
```

This gives you the Wi-Fi connection name needed for permanent static IP.

---

# Temporary Static IP

Temporary means it lasts until reboot, reconnect, or NetworkManager resets it.

## 5. Pick an unused IP

Example:

```bash
192.168.1.50
```

Check if it is already used:

```bash
ping -c 3 192.168.1.50
```

If it says unreachable or no replies, it is probably available.

## 6. Set temporary static IP on Wi-Fi

Since your active device is `wlo1`:

```bash
sudo ip addr flush dev wlo1
sudo ip addr add 192.168.1.50/24 dev wlo1
sudo ip link set wlo1 up
sudo ip route add default via 192.168.1.1
```

Set temporary DNS:

```bash
sudo resolvectl dns wlo1 1.1.1.1 8.8.8.8
sudo resolvectl domain wlo1 "~."
```

## 7. Verify it worked

```bash
ip a show wlo1
ip route
ping -c 3 192.168.1.1
ping -c 3 8.8.8.8
ping -c 3 google.com
```

You want:

```bash
inet 192.168.1.50/24
default via 192.168.1.1 dev wlo1
```

---

# Undo Temporary Static IP

## 8. Return to DHCP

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

You should get a normal dynamic IP again, like:

```bash
192.168.1.xxx/24
```

---

# Permanent Static IP

Permanent means it survives reboot.

## 9. Find the Wi-Fi connection name

```bash
nmcli connection show
```

Look for your active Wi-Fi profile name.

Or:

```bash
nmcli connection show --active
```

Example:

```bash
NAME        UUID                                  TYPE  DEVICE
MyWiFi      xxxx-xxxx-xxxx                       wifi  wlo1
```

Your connection name would be:

```bash
MyWiFi
```

## 10. Set permanent static IP

Replace `MyWiFi` with your real connection name:

```bash
sudo nmcli connection modify "MyWiFi" ipv4.addresses 192.168.1.50/24
sudo nmcli connection modify "MyWiFi" ipv4.gateway 192.168.1.1
sudo nmcli connection modify "MyWiFi" ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection modify "MyWiFi" ipv4.method manual
```

Restart the connection:

```bash
sudo nmcli connection down "MyWiFi"
sudo nmcli connection up "MyWiFi"
```

## 11. Verify permanent static IP

```bash
ip a show wlo1
ip route
nmcli device status
```

You want:

```bash
inet 192.168.1.50/24
default via 192.168.1.1
```

---

# Undo Permanent Static IP

Replace `MyWiFi` with your real connection name:

```bash
sudo nmcli connection modify "MyWiFi" ipv4.method auto
sudo nmcli connection modify "MyWiFi" ipv4.addresses ""
sudo nmcli connection modify "MyWiFi" ipv4.gateway ""
sudo nmcli connection modify "MyWiFi" ipv4.dns ""
sudo nmcli connection down "MyWiFi"
sudo nmcli connection up "MyWiFi"
```

Verify DHCP came back:

```bash
ip a show wlo1
```

---

# For Your Netgear TFTP Recovery

Use Ethernet, not Wi-Fi.

When the Ethernet cable is plugged into the router LAN port:

```bash
ip a
```

Find Ethernet:

```bash
enp2s0
```

Set temporary TFTP IP:

```bash
sudo ip addr flush dev enp2s0
sudo ip addr add 192.168.1.10/24 dev enp2s0
sudo ip link set enp2s0 up
```

Verify:

```bash
ip a show enp2s0
```

Undo after flashing:

```bash
sudo ip addr flush dev enp2s0
sudo dhclient enp2s0
```
