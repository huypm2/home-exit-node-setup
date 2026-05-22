# Configure the home Linux machine as a Tailscale exit node

Target: Fedora 43 desktop, Tailscale already installed and signed in to your
existing tailnet. Goal: make this machine an approved exit node so the iPhone
(enrolled per [iphone-preauth-setup.md](iphone-preauth-setup.md)) can egress
the internet through your home IP.

---

## 1. Verify current state

```bash
tailscale status        # confirm logged in and connected
tailscale ip -4         # note this machine's tailnet IP
ip route get 1.1.1.1    # find your default outbound interface (e.g. wlp3s0)
```

## 2. Enable IP forwarding (kernel)

Tailscale won't route exit-node traffic without IP forwarding. Create
`/etc/sysctl.d/99-tailscale.conf`:

```
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

Apply and verify:

```bash
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sysctl net.ipv4.ip_forward      # should print 1
```

## 3. Advertise this machine as an exit node

Use `tailscale set` (modern syntax — won't reset your other flags like
`tailscale up` would):

```bash
sudo tailscale set --advertise-exit-node
```

Verify:

```bash
tailscale status --json | jq '.Self.AdvertisedRoutes'
# should include "0.0.0.0/0" and "::/0"
```

## 4. Approve the exit-node route in the admin console

Advertising is not enough — the route must be approved server-side before any
client can use it.

Admin console → **Machines** → this machine → **⋯** → **Edit route settings**
→ toggle **Use as exit node** on → **Save**.

While you're in this menu, also:

- **Disable key expiry** on this machine. Default is 180 days, after which
  the node drops offline and needs reauth — bad for an always-on home exit.

## 5. Firewall (firewalld on Fedora)

Tailscale installs its own nftables rules under the `tailscale-*` table and
handles forwarding internally. But firewalld on Fedora can still drop
forwarded traffic — add the `tailscale0` interface to the trusted zone:

```bash
sudo firewall-cmd --zone=trusted --add-interface=tailscale0 --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=trusted --list-interfaces    # should list tailscale0
```

If you've customized zones, also confirm masquerading is on for the outbound
zone:

```bash
sudo firewall-cmd --zone=public --query-masquerade    # should say "yes"
```

## 6. Make sure `tailscaled` survives reboots

Should already be set up at install time, but verify:

```bash
systemctl is-enabled tailscaled     # enabled
systemctl is-active tailscaled      # active
```

If not:

```bash
sudo systemctl enable --now tailscaled
```

## 7. DNS — avoid leaking to the carrier

When the iPhone uses your exit node, DNS queries also go via this machine —
_unless_ the iPhone keeps using its carrier resolver, which leaks the names
of sites you visit even though traffic is tunneled.

Admin console → **DNS** → **Nameservers** → add either:

- `1.1.1.1` (Cloudflare) or `9.9.9.9` (Quad9), **or**
- your home router's LAN IP if it runs its own resolver (e.g. Pi-hole)

Then toggle **Override local DNS** on. iOS Tailscale honors this when the
exit node is active.

## 8. Test end-to-end from the iPhone

After the iPhone is enrolled and you've selected this machine as exit node
in the iOS app:

1. Safari → `https://ifconfig.me`
   - **Expected:** your home ISP's public IP.
2. Safari → `https://dnsleaktest.com` → run extended test
   - **Expected:** resolvers you configured in step 7, not your carrier's.
3. Toggle Tailscale **off** on the iPhone → revisit `ifconfig.me`
   - **Expected:** carrier IP. Confirms the tunnel was actually doing the
     work above.

## 9. Operational notes

- **CGNAT is irrelevant here.** Unlike a raw WireGuard server you'd
  port-forward to, Tailscale uses DERP relays and NAT traversal — even on a
  CGNAT'd ISP, the iPhone can still reach the exit node.
- **Throughput** is capped by your **home upload bandwidth**. A 20 Mbps up
  plan is the ceiling for iPhone traffic going through this exit.
- **Power management** — if the home machine is a laptop, set it to "never
  sleep on AC power" (`gnome-control-center power`), otherwise the exit
  node disappears every time it suspends.
- **Reachability of the home machine itself** — even without exit-node mode,
  the iPhone can always SSH/HTTP directly to this machine's tailnet IP
  (`tailscale ip -4` from step 1). That's useful for remote admin separately
  from "tunnel my whole iPhone."

## 10. Troubleshooting

| Symptom                                          | Likely cause / fix                                                                        |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| iPhone selects exit node, internet stops working | IP forwarding off (step 2), or firewalld blocking `tailscale0` (step 5)                   |
| Exit-node option missing in iOS app              | Route not approved in admin console (step 4)                                              |
| `ifconfig.me` from iPhone still shows carrier IP | Exit node not actually selected; or "Allow LAN access" is bypassing it                    |
| DNS shows carrier resolvers                      | "Override local DNS" not enabled (step 7)                                                 |
| Works on Wi-Fi but not LTE                       | Carrier UDP blocking — Tailscale falls back to DERP automatically, transparent but slower |
| Exit node randomly drops every few months        | Key expiry not disabled (step 4)                                                          |
