# Add an iPhone to an existing Tailnet without OAuth login

Goal: enroll an iPhone into a Tailscale tailnet using a **pre-auth key** so the
device joins as `tag:phone` and never goes through a Google/OAuth login on the
phone itself.

---

## 1. Define the tag in your tailnet policy

Admin console → **Access Controls** → edit the policy file.

Add (or extend) `tagOwners` so your user is allowed to mint devices with
`tag:phone`:

```jsonc
{
  "tagOwners": {
    "tag:phone": ["your-user@example.com"],
  },
}
```

Save the policy. The tag is now mintable.

> The device will be _owned by the tag_, not by your user identity. That's the
> point — no Gmail association on the iPhone.

## 2. (Optional) Make sure the ACL lets `tag:phone` do what you need

A minimal rule allowing the phone to reach everything you own and use exit
nodes:

```jsonc
{
  "acls": [{ "action": "accept", "src": ["tag:phone"], "dst": ["*:*"] }],
}
```

If you want the phone to use your home machine as an **exit node**, that's
controlled per-device (admin console → Machines → home box → ⋯ → Edit route
settings → enable "Use as exit node"). ACL-wise, `accept ... dst: ["*:*"]`
already covers `autogroup:internet`.

## 3. Generate the pre-auth key

Admin console → **Settings** → **Keys** → **Generate auth key**.

Recommended settings for a single iPhone:

| Field        | Value                                                     |
| ------------ | --------------------------------------------------------- |
| Description  | `iphone enrollment`                                       |
| Reusable     | **Off** (single-use)                                      |
| Ephemeral    | **Off** (device persists across reboots)                  |
| Pre-approved | **On** (device is active immediately, no manual approval) |
| Tags         | `tag:phone`                                               |
| Expiration   | 24h (just needs to outlast the enrollment window)         |

Click **Generate key**. You'll get a string starting with `tskey-auth-…`.

**Copy it now** — the admin console won't show it again. Treat it like a
password until it's been used; anyone with this key can attach a device to your
tailnet as `tag:phone`.

## 4. Get the key onto the iPhone

Two easy ways:

- **AirDrop / iMessage to yourself** — paste the key into a note or message
  and open it on the phone.
- **QR code** — on a desktop, encode the key:

  ```bash
  qrencode -t ansiutf8 "tskey-auth-…"
  ```

  then scan the terminal with the iPhone camera and copy the text.

## 5. Enroll the iPhone

1. Install **Tailscale** from the App Store (if not already installed).
2. Open the app. On the sign-in screen, tap **"Sign in with another method"**
   (or **"Use auth key"** — exact label may vary by version).
3. Paste the `tskey-auth-…` value.
4. Tap **Sign in**.

iOS will prompt to install a VPN configuration profile — approve it. The phone
joins the tailnet immediately. In the admin console it should appear under
**Machines** owned by `tag:phone`.

## 6. Turn on the exit node (optional)

To make all iPhone traffic egress through your home machine's IP:

1. On the home Linux box, ensure it's advertising as an exit node:

   ```bash
   sudo tailscale up --advertise-exit-node
   ```

2. In the admin console, approve the exit-node route for that machine
   (Machines → home box → ⋯ → Edit route settings → enable the exit-node
   route).
3. On the iPhone, open the Tailscale app → **Exit Node** → pick the home box.

Verify from the iPhone (with Safari or any browser):

- `https://ifconfig.me` should show your **home ISP's public IP**, not your
  carrier's.

## 7. Clean up

- If the auth key wasn't single-use, **revoke it** in the admin console once
  the iPhone is enrolled.
- If you ever lose the iPhone, go to **Machines** in the admin console and
  delete or disable the `tag:phone` device — no impact on your user account.

---

## Troubleshooting

- **"This key has been used" / enrollment fails** — single-use keys can only
  enroll one device. Generate a new one.
- **Device shows up but ACL denies it** — re-check the `tag:phone` ACL rules;
  by default a tagged device has _no_ access unless granted.
- **Exit node option is greyed out on iPhone** — the home machine's exit-node
  route isn't approved yet in the admin console.
- **iPhone egresses carrier IP instead of home IP** — exit node not selected
  in the iOS app, or DNS is leaking; set the home machine's DNS in the tailnet
  DNS settings or enable "Override local DNS" on the phone.
