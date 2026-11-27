# Connecting to the WEWIN VPN 

**Applies to:** WEWIN laptops | **Owner:** Network Team | **Reviewed:** January 2026

The VPN gives you access to internal systems when you are not in a WEWIN
office. You do not need it for email, Teams or anything on the web.

## First time setup on a new laptop

New laptops ship with the VPN client already installed. If yours does not have
it:

1. Open **Company Portal** from the Start menu.
2. Search for **WEWIN VPN**.
3. Click **Install**. It takes about three minutes.
4. Restart the laptop. The client does not work properly until you do.
5. Open **WEWIN VPN** from the Start menu. The server address fills in by
   itself. If it is blank, enter **vpn.wewin.com**.

You do not need a separate VPN password. Sign in with your WEWIN account.

## If the VPN will not connect

Work through these in order. Most failures are the first one.

1. **Check you are actually on a network.** Open a web page first. Hotel and
   airport wifi often needs you to accept terms in a browser before anything
   else works, and the VPN cannot do that for you.
2. **Restart the client**, not just the connection. Quit it from the system
   tray and reopen it.
3. **Check the clock.** If your laptop's time is more than five minutes out,
   the connection is rejected with a generic error. This is the cause people
   never guess.
4. **Try the backup gateway.** In the client, change the server to
   **vpn2.wewin.com**. If that works, the main gateway has a problem and you
   should say so when you raise a ticket.
5. **Restart the laptop.**

## If it connects then drops after a few seconds

This is almost always a second VPN or a network filtering tool installed on
the same machine, often from a previous employer or a personal subscription.
Two VPN clients cannot run at once. Uninstall the other one.

## If it says "cannot reach the gateway"

Your network is blocking the connection. This is common on guest wifi,
conference wifi and some home routers with strict firewalls. Test by
connecting your laptop to your phone's hotspot. If the VPN works on the
hotspot, the network you were on is the problem, not the VPN.

## What to include when you raise a ticket

The exact error text, whether it works on a phone hotspot, and whether you
have ever connected successfully from this location before.
