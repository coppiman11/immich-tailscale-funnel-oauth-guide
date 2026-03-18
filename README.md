# Secure Remote Access for Immich on Unraid
### Using Tailscale Funnel + Google OAuth

A step-by-step guide for Unraid 7 users.
No port forwarding. No reverse proxy. No certificate management.

---

## What This Guide Covers

This guide walks you through setting up secure, public remote access to your self-hosted Immich instance running on Unraid 7. By the end, you will have:

- A public HTTPS URL for your Immich server (e.g., `https://yourserver.your-tailnet.ts.net`)
- Google OAuth protecting the login, so only authorized Google accounts can access it
- No open ports on your router
- No reverse proxy or certificate management to maintain
- A setup that is independent of Immich updates and survives server reboots

This approach uses **Tailscale Funnel at the system level** on Unraid, which means it is completely decoupled from Immich. You can update, rebuild, or even reinstall Immich without touching the networking.

---

## Prerequisites

- **Unraid 7** with the Tailscale plugin installed and signed in to your Tailnet
- **Immich** installed and working on Unraid (accessible locally via IP:port). It does not matter how Immich was installed (Docker Compose Manager, Community Apps template, or manual setup). Since Funnel operates at the system level, it simply forwards traffic to whatever is listening on Immich's port.
- **A Tailscale account** (free tier supports up to 3 users and 100 devices)
- **A Google account** for each user who will access Immich
- **2FA enabled** on all Google accounts that will be used for login

> **Tip:** You can verify your Tailscale plugin is working by going to **Settings > Tailscale** in the Unraid web UI. You should see your connection status, hostname, DNS name, and Tailscale IPs.

---

## How It All Works Together

Before diving into the setup, here is a high-level overview of how the pieces connect.

**Tailscale Funnel** exposes your Immich instance to the public internet through a secure HTTPS URL. Tailscale handles the certificate automatically. No ports are opened on your router because traffic flows through Tailscale's relay network.

**Google OAuth** protects the Immich login page. Instead of a username/password that attackers could brute-force, users must authenticate through Google. Only pre-approved Google accounts can log in.

The request flow looks like this:

1. A user visits your Immich URL from anywhere in the world
2. Tailscale Funnel receives the HTTPS request and forwards it to Immich on your server
3. Immich says: "Who are you? Go prove your identity with Google."
4. The user logs in with their Google account
5. Google confirms the identity back to Immich
6. Immich checks: is this email in my allowed users list? If yes, access granted.

```
Your phone (anywhere in the world)
    ↓ HTTPS request
Tailscale Funnel (public internet → encrypted tunnel)
    ↓
Immich container on Unraid
    ↓ "Who are you?"
Google OAuth ("Let me verify this person")
    ↓ "This is user@gmail.com"
Immich: "OK, you're on my list. Welcome."
```

> **Tip:** Funnel only exposes what you explicitly configure. Your other containers (Plex, qBittorrent, etc.) remain completely invisible to the internet.

---

## Phase 1: Tailscale Funnel Setup

### Step 1: Verify Your Tailscale Plugin

In the Unraid web UI, go to **Settings > Tailscale**. Confirm you are signed in and connected. Note your **MagicDNS suffix** (e.g., `tailcb62ea.ts.net`). Your Funnel URL will be based on this.

### Step 2: Enable HTTPS Certificates

This is done on Tailscale's website, not in Unraid:

1. Go to https://login.tailscale.com/admin/dns
2. Scroll down to the **HTTPS Certificates** section
3. Make sure it is **enabled**. If not, enable it.

This allows Tailscale to issue valid HTTPS certificates for your `*.ts.net` URLs.

### Step 3: Enable Funnel in Your ACL Policy

Still on the Tailscale admin console:

1. Go to https://login.tailscale.com/admin/acls/file
2. Make sure your policy includes a `nodeAttrs` section that allows Funnel:

```json
"nodeAttrs": [
  {
    "target": ["autogroup:member"],
    "attr": ["funnel"]
  }
]
```

This tells Tailscale that any device owned by a member of your Tailnet is allowed to use Funnel. If this section does not exist, add it to your ACL policy.

### Step 4: Start Funnel

Open the Unraid terminal (the `>_` icon in the top-right of the Unraid web UI) and run:

```bash
tailscale funnel --https=443 http://127.0.0.1:2283
```

This runs in the foreground. Here is what each part means:

- `tailscale funnel` tells Tailscale to use the Funnel feature (public internet access)
- `--https=443` listens for HTTPS traffic on port 443 (the standard HTTPS port)
- `http://127.0.0.1:2283` forwards traffic to Immich running locally on port 2283

> **Tip:** Replace `2283` with whatever port your Immich instance uses. Check your local Immich URL to confirm (e.g., `192.168.1.x:2283`).

You should see output similar to:

```
Available on the internet:
https://yourserver.your-tailnet.ts.net/
|-- proxy http://127.0.0.1:2283
```

### Step 5: Test Funnel

On your phone, disable WiFi (use mobile data) and open the URL shown in the output. You should see the Immich login page with a valid HTTPS padlock icon.

> **Warning:** If the page does not load, wait a minute and try again. Funnel can take a short time to propagate through Tailscale's relay network after first setup. If it still does not work, try stopping (Ctrl+C) and restarting the command.

### Step 6: Make Funnel Persistent

The foreground command stops when you close the terminal. To keep it running, use tmux:

```bash
tmux new-session -d -s funnel 'tailscale funnel --https=443 http://127.0.0.1:2283'
```

This creates a detached tmux session named "funnel" that runs in the background. You can check on it anytime with:

```bash
tmux attach -t funnel
```

Detach again with `Ctrl+B`, then `D`.

### Step 7: Survive Reboots

To make Funnel start automatically when your Unraid server boots:

1. Go to **Settings > User Scripts** in Unraid (install the User Scripts plugin from Community Apps if you do not have it)
2. Click **Add New Script**
3. Name it something like `tailscale-funnel-immich`
4. Click the gear icon and **Edit Script**
5. Paste the following:

```bash
#!/bin/bash
# Wait for Tailscale to be fully connected after boot
sleep 30
# Start Funnel in a tmux session
tmux new-session -d -s funnel 'tailscale funnel --https=443 http://127.0.0.1:2283'
```

6. Save the script
7. Set the schedule to **At Startup of Array**

> **Tip:** The `sleep 30` gives Tailscale time to connect after a reboot before we try to start Funnel. Without it, the command might run before Tailscale is ready.

---

## Phase 2: Google OAuth Setup

### Step 1: Create a Google Cloud Project

1. Go to https://console.cloud.google.com/ and sign in with a Google account
2. Click the project dropdown at the top and select **New Project**
3. Name it something like `Immich` or `Home Server`
4. Click **Create** and make sure the new project is selected

### Step 2: Configure the OAuth Consent Screen

1. In the left sidebar, go to **APIs & Services > OAuth consent screen**
2. Select **External** as the user type
3. Fill in the App name (e.g., `Immich`), User support email, and Developer contact email
4. Click through the remaining sections (Scopes, Test Users) without adding anything
5. Save and continue

> **Tip:** The Google Cloud Console UI changes frequently. You may see a slightly different layout, but the same fields will be there. Look for App Information, Audience, and Contact Information sections.

### Step 3: Create OAuth Credentials

1. Go to **Clients** in the left sidebar (or **Credentials**)
2. Click **Create Client** (or **Create OAuth Client ID**)
3. Application type: **Web application**
4. Name: `Immich Web` (or anything descriptive)
5. Under **Authorized redirect URIs**, add these three:

```
https://yourserver.your-tailnet.ts.net/auth/login
https://yourserver.your-tailnet.ts.net/user-settings
https://yourserver.your-tailnet.ts.net/api/oauth/mobile-redirect
```

> **Warning:** Replace `yourserver.your-tailnet.ts.net` with your actual Tailscale Funnel URL. These URIs must match exactly, including the `https://` and path.

What each redirect URI does:

- `/auth/login` : where Google sends users back after web login
- `/user-settings` : where Google sends users back when linking accounts from settings
- `/api/oauth/mobile-redirect` : where Google sends users back from the Immich mobile app

6. Click **Create**
7. Google will show you a **Client ID** and a **Client Secret**. Copy both and save them somewhere safe. You will need them in the next phase.

### Step 4: Add Test Users

Since the app is in "Testing" status, only users you explicitly add can log in:

1. In the left sidebar, click **Audience**
2. Find the **Test Users** section
3. Add the Google email address of every user who will access Immich

---

## Phase 3: Immich OAuth Configuration

### Step 1: Open Immich Admin Settings

1. Open Immich (you can use your local address or the new Funnel URL)
2. Log in with your admin account
3. Go to **Administration > Settings > Authentication Settings > OAuth**

### Step 2: Configure OAuth Settings

Enable OAuth and fill in the following:

| Setting | Value |
|---------|-------|
| **Issuer URL** | `https://accounts.google.com` |
| **Client ID** | Your Client ID from Google |
| **Client Secret** | Your Client Secret from Google |
| **Scope** | `openid email profile` |
| **Button text** | `Login with Google` |
| **Auto Register** | **Disabled** |
| **Auto Launch** | Your preference (see note below) |
| **Mobile Redirect URI Override** | **Enabled** |
| **Mobile Redirect URI** | `https://yourserver.your-tailnet.ts.net/api/oauth/mobile-redirect` |

Leave any other fields at their defaults.

**Auto Launch note:** If enabled, visiting Immich immediately redirects to Google login instead of showing the Immich login page first. This is convenient but means you never see the Immich login screen.

> **Warning:** Replace the Mobile Redirect URI with your actual Funnel URL followed by `/api/oauth/mobile-redirect`.

### Step 3: Test OAuth (Before Disabling Passwords)

1. Click **Save** in Immich
2. Open a private/incognito browser window
3. Go to your Funnel URL
4. You should see a "Login with Google" button
5. Click it and log in with a Google account that matches an existing Immich user
6. Confirm you can access Immich

> **Warning:** Do NOT disable password login yet. Make sure every user can log in via OAuth first. If you disable passwords before confirming OAuth works, you could lock yourself out.

### Step 4: Test the Mobile App

1. Log out of the Immich app on your phone
2. Set the server URL to your Funnel URL (e.g., `https://yourserver.your-tailnet.ts.net`)
3. You should see the "Login with Google" option
4. Log in and confirm it works

### Step 5: Test All Users

Have every user log in via Google OAuth on both web and mobile before proceeding. Their Immich account email must match their Google account email.

> **Tip:** If a user's Immich email does not match their Google email, update it in **Immich Administration > Users** before they try to log in with OAuth.

### Step 6: Disable Password Login

Once all users have confirmed OAuth works:

1. Go to **Administration > Settings > Authentication Settings > Password Login**
2. Disable it
3. Save

Now the only way to log in to Immich is through Google OAuth. No password to brute-force.

---

## Sharing With External Users

Even though Immich is protected by OAuth, you can still share photos and albums with people who do not have an account. Immich's **shared links** feature generates a public URL that anyone with the link can view. No login required.

This works because the Funnel URL is publicly accessible. OAuth only protects the main Immich login, not individually shared links.

---

## Security Summary

- **No open ports** on your router. Traffic goes through Tailscale's encrypted relay.
- **Valid HTTPS certificate** managed automatically by Tailscale.
- **Google OAuth** replaces password login. Attackers cannot brute-force credentials.
- **Auto-registration disabled** in Immich. Even valid Google accounts are rejected unless pre-registered.
- **Google Cloud test users restriction** adds another layer: only listed Google accounts can even attempt OAuth.
- **2FA on Google accounts** protects the authentication chain.
- **Only Immich is exposed.** Other containers on your server remain invisible to the internet.

---

## Troubleshooting

### Funnel URL not loading

Wait a minute and try again. Funnel can take time to propagate after initial setup. If it persists, stop and restart the tmux session:

```bash
tmux kill-session -t funnel
tmux new-session -d -s funnel 'tailscale funnel --https=443 http://127.0.0.1:2283'
```

### "Funnel not available" error

Check that your Tailscale ACL policy includes the `nodeAttrs` section allowing Funnel (see Phase 1, Step 3).

### OAuth redirect error

Double-check that the redirect URIs in Google Cloud Console match your Funnel URL exactly, including `https://` and the correct path.

### User cannot log in via OAuth

Verify three things:
1. Their Google email is added as a test user in Google Cloud Console
2. Their Immich account email matches their Google account email
3. They have an existing Immich account (auto-registration is disabled)

### Funnel stops after reboot

Confirm the User Script is set to "At Startup of Array" and the script contents are correct. Check the User Scripts log for errors.

### Background mode (--bg) not working

This is a known quirk with some Tailscale plugin versions on Unraid. The tmux approach described in this guide works around this issue.

---

## Ongoing Maintenance

This setup requires very little ongoing maintenance:

- **Immich updates:** Update normally. Funnel is at the system level and is not affected by Immich updates.
- **Adding new users:** Add them as test users in Google Cloud Console (Audience section), then create their account in Immich with a matching Google email.
- **Tailscale updates:** The Tailscale plugin updates through Unraid's plugin system. Funnel should continue working after updates.
- **Removing Funnel:** If you ever want to stop public access, run: `tailscale funnel --https=443 off`

---

## Why This Approach?

### Why Tailscale Funnel instead of a reverse proxy?

A reverse proxy (like Nginx Proxy Manager or Caddy) requires port forwarding on your router, DNS configuration, and certificate management. Funnel handles all of this with a single command and zero router configuration.

### Why system-level Funnel instead of per-container Tailscale?

Immich installed via Docker Compose Manager on Unraid does not support Unraid's native "Use Tailscale" toggle (that feature only works with containers managed through Unraid's Docker UI). Running Funnel at the system level avoids this limitation entirely and is also more future-proof, as it is decoupled from any container configuration.

### Why Google OAuth instead of just a password?

A publicly accessible login page with only password protection is vulnerable to brute-force attacks. Google OAuth delegates authentication to Google's infrastructure, which includes rate limiting, suspicious activity detection, and 2FA support. Combined with disabled auto-registration, this creates a strong security barrier.

### What about privacy concerns with Google OAuth?

Google learns that you logged into something at your `*.ts.net` URL and when you logged in. Google does NOT see your photos, albums, or any Immich content. For most self-hosters, this is an acceptable tradeoff compared to the security risk of password-based login exposed to the internet.

---

## Further Reading

- [Tailscale Funnel documentation](https://tailscale.com/kb/1223/tailscale-funnel/)
- [Immich OAuth documentation](https://docs.immich.app/administration/oauth/)
- [Unraid Tailscale integration](https://docs.unraid.net/unraid-os/system-administration/secure-your-server/tailscale/)
- [Google OAuth setup](https://developers.google.com/identity/protocols/oauth2)

---

## Credits

This guide was inspired by [Nobo's Immich setup guide](https://note.com/nobo5/n/nd053d1d197d3) for TrueNAS, adapted for Unraid 7 with a system-level Tailscale approach.
