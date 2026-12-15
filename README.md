# Domain policy routing

Route any set of domains through a secondary network interface (for example a wired Ethernet NIC) while all other traffic stays on the default interface (for example Wi-Fi).

## Files

- `policy-route` — reads `/etc/policy-route.conf`, resolves A/AAAA records for the configured domains, maintains policy routing table 100 and rules for the secondary interface, and cleans them up when that interface goes away.
- `policy-route.conf.example` — configuration example (`DOMAINS`, optional explicit `IFACE`, table/priority overrides).
- `policy-route.service` + `policy-route.timer` — refresh the routes on boot and every minute.
- `90-policy-route` — NetworkManager dispatcher hook to reapply/clean immediately on link changes.

## Install

```sh
sudo install -m 755 policy-route /usr/local/bin/policy-route
sudo install -m 644 policy-route.service /etc/systemd/system/policy-route.service
sudo install -m 644 policy-route.timer /etc/systemd/system/policy-route.timer
sudo install -m 755 90-policy-route /etc/NetworkManager/dispatcher.d/90-policy-route
sudo install -m 644 policy-route.conf.example /etc/policy-route.conf
```

Edit `/etc/policy-route.conf`:

```sh
DOMAINS="opencode.ai example.com"   # space-separated; add subdomains explicitly if needed
IFACE="auto"                        # or eth0 / enp3s0 / enx... / any interface name
```

For a NetworkManager wired connection, keep it as a backup default (higher metric than Wi-Fi) so policy rules are what send the configured domains through it:

```sh
WIRED_CONN=$(nmcli -t -f NAME,TYPE,DEVICE con show --active | awk -F: '$2=="802-3-ethernet" && $3!="" {print $1; exit}')
sudo nmcli connection modify "$WIRED_CONN" ipv4.route-metric 700 ipv6.never-default yes
```

Then enable the timer/service:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now policy-route.timer
sudo systemctl start policy-route.service
```

`IFACE="auto"` picks a connected physical Ethernet NIC regardless of interface name. Set an explicit interface name for other setups (Wi-Fi/Ethernet/VPN interface that has an IPv4 default route in the main table).

## Check

```sh
ip -4 rule | grep 'lookup 100'
ip -6 rule | grep 'lookup 100'
ip -4 route show table 100
ip -6 route show table 100
curl -s -o /dev/null -w '%{local_ip} %{http_code}\n' https://opencode.ai
```

Change `DOMAINS` in `/etc/policy-route.conf` and restart `policy-route.service` (or wait for the 1-minute timer) to add or remove domains.

## Notes

- Routing is by resolved IP, not DNS name. Domains behind shared/CDN IPs may affect other hostnames on that IP; subdomains with different IPs must be listed separately.
- Policy rules are refreshed every minute and on link changes; if DNS is temporarily unavailable the last working rules are kept.
- All listed domains share the same secondary interface and routing table (`TABLE`, default `100`).
