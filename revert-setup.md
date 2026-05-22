# Revert the home-exit Tailscale VPN setup

Undoes everything added by [iphone-preauth-setup.md](iphone-preauth-setup.md)
and [home-exit-node-setup.md](home-exit-node-setup.md) so the home machine
and tailnet return to roughly their pre-setup state.

> **Scope:** Tailscale itself is **not** uninstalled — it was running on this
> machine before this setup, and removing it would disrupt your existing
> tailnet connection. Only the additions made by the setup docs are reverted.

**Order matters.** Do the iPhone side first, then admin console, then the
home machine. That way no client tries to use the exit node mid-teardown.

---

## 1. iPhone side

### Stop using the exit node

- iPhone → Tailscale app → **Exit Node** → tap **None**.
- Optional: toggle Tailscale off in the iOS app entirely.

### Remove the iPhone from the tailnet

- Admin console → **Machines** → find the iPhone (owned by `tag:phone`) →
  **⋯** → **Delete**.
- On the iPhone: Tailscale app → **Settings** → **Log out**.
- iOS **Settings** → **General** → **VPN & Device Management** → remove the
  Tailscale VPN profile.
- Optional: delete the Tailscale app from the iPhone.

## 2. Admin console cleanup

### Disable the exit-node route on the home machine

- **Machines** → home box → **⋯** → **Edit route settings** → toggle
  **Use as exit node** off → **Save**.

### Re-enable key expiry on the home machine

(Only if you disabled it in step 4 of the home-exit setup.)

- Same menu → **Disable key expiry** → toggle off.

### Revert DNS changes

(Only if you actually changed DNS in step 7 of the home-exit setup.)

- **DNS** → **Nameservers** → remove the nameservers you added (e.g.
  `1.1.1.1`) if they weren't there before.
- Toggle **Override local DNS** off if you turned it on.

### Remove the `tag:phone` ACL rules

- **Access Controls** → edit policy.
- Remove the ACL entry granting `tag:phone` access:
  ```jsonc
  { "action": "accept", "src": ["tag:phone"], "dst": ["*:*"] }
  ```
- Remove the `tagOwners` entry for `tag:phone`:
  ```jsonc
  "tagOwners": { "tag:phone": ["your-user@example.com"] }
  ```
- Save. The admin console will reject the policy if any device is still
  tagged `tag:phone` — make sure step 1's iPhone deletion happened first.

### Revoke leftover auth keys

- **Settings** → **Keys** → find any unused `tskey-auth-…` with description
  `iphone enrollment` → **Revoke**. (Single-use keys that were already
  consumed will already be gone.)

## 3. Home machine cleanup

### Stop advertising as exit node

```bash
sudo tailscale set --advertise-exit-node=false
```

Verify:

```bash
tailscale status --json | jq '.Self.AdvertisedRoutes'
# should no longer include "0.0.0.0/0" / "::/0"
```

### Disable IP forwarding

```bash
sudo rm /etc/sysctl.d/99-tailscale.conf
sudo sysctl --system        # reloads all sysctl drop-ins
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

> If this still prints `1`, something else on this machine also enabled
> forwarding (Docker often does). Leave it — it's not our drop-in. Our
> file is gone, and that's the only thing this teardown is responsible for.

### Remove `tailscale0` from firewalld trusted zone

```bash
sudo firewall-cmd --zone=trusted --remove-interface=tailscale0 --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=trusted --list-interfaces
# should no longer list tailscale0
```

### Leave `tailscaled` running

You presumably want Tailscale itself to keep working — you had it before
this setup. Do **not** `systemctl disable tailscaled` or `dnf remove
tailscale` unless you genuinely want to leave the tailnet entirely.

If you _do_ want to fully uninstall:

```bash
sudo tailscale logout
sudo systemctl disable --now tailscaled
sudo dnf remove tailscale
sudo rm -rf /var/lib/tailscale
```

## 4. Verify the revert

After teardown:

- `tailscale status` — still connected to the tailnet, no `0.0.0.0/0` in
  advertised routes.
- Admin console → **Machines** — iPhone is gone, home machine has no
  approved exit-node route.
- Admin console → **DNS** — matches whatever you had before this setup.
- Admin console → **Access Controls** — `tag:phone` no longer referenced.
- iPhone — no Tailscale interface, default carrier-IP egress everywhere.

## 5. Cleanup the docs (optional)

If you don't want to keep this directory around:

```bash
rm -r /home/huy/dev/local-vpn
```
