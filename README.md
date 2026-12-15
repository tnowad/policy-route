# opencode-policy-route

Route `opencode.ai` through a wired Ethernet interface while all other traffic stays on Wi-Fi.

## Files

- `opencode-route` — resolves `opencode.ai` A/AAAA records, maintains routing table 100 and policy rules for the wired NIC, and cleans them up when the NIC is unplugged.
- `opencode-route.service` + `opencode-route.timer` — refresh the route every minute and on boot.
- `90-opencode-route` — NetworkManager dispatcher hook to reapply/clean immediately on link changes.

## Install

```sh
sudo install -m 755 opencode-route /usr/local/bin/opencode-route
sudo install -m 644 opencode-route.service /etc/systemd/system/opencode-route.service
sudo install -m 644 opencode-route.timer /etc/systemd/system/opencode-route.timer
sudo install -m 755 90-opencode-route /etc/NetworkManager/dispatcher.d/90-opencode-route

# Use your active wired connection name (not hardcoded):
WIRED_CONN=$(nmcli -t -f NAME,TYPE,DEVICE con show --active | awk -F: '$2=="802-3-ethernet" && $3!="" {print $1; exit}')
sudo nmcli connection modify "$WIRED_CONN" ipv4.route-metric 700 ipv6.never-default yes
sudo systemctl daemon-reload
sudo systemctl enable --now opencode-route.timer
sudo systemctl start opencode-route.service
```

`opencode-route` auto-detects any connected physical Ethernet interface (Ethernet name such as `eth0`, `enp3s0`, `enx...` doesn't matter), so no interface name needs editing. The wired connection keeps its default route metric at 700 so Wi-Fi (metric 600) remains the normal default, while policy rules for `opencode.ai` select the wired interface via table 100.

## Check

```sh
ip -4 rule | grep 'lookup 100'
ip -6 rule | grep 'lookup 100'
ip route get 104.18.10.66
curl -s -o /dev/null -w '%{local_ip} %{http_code}\n' https://opencode.ai
```
