# Monero Merchant — Community App Store for Umbrel

One-click installation of [Monero Merchant](https://moneromerchant.com) on your Umbrel home server.

## Install

1. On your Umbrel dashboard, open the **App Store**
2. Click the three-dots menu → **Add Store**
3. Enter this URL:
   ```
   https://github.com/MaurerAnton/monero-merchant-umbrel-store
   ```
4. Find **Monero Merchant** and click **Install**
5. Configure settings in the GUI form and click **Start**

## What's Included

- Full Monero Merchant backend stack
- MoneroPay payment processor
- Monero wallet RPC
- PostgreSQL databases
- Built-in admin dashboard at `http://umbrel.local:8080`

## Connect POS Clients

| Method | URL |
|--------|-----|
| Local | `http://umbrel.local:8080` |
| Tor | Check the app page for the hidden service address |
| Tailscale | `http://<umbrel-ip>:8080` |

## Source

The main repository: https://github.com/Monero-Merchant/monero-merchant
