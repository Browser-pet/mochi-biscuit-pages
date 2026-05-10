# Privacy Policy — Mochi & Biscuit Browser Pets

_Last updated: [09/05/2026]_

Mochi & Biscuit Browser Pets is a Chrome extension that displays an
animated cat or dog at the bottom of your browser windows. This privacy
policy explains what data the extension stores and what it sends over
the network.

## What we store locally

The extension uses Chrome's built-in `chrome.storage` API to remember
the following on your own device:

- Your pet's name, breed, type (cat or dog), and chosen settings
- The list of websites where you've hidden the pet
- The total number of times you've petted the pet (a stat shown in the popup)
- Whether premium has been unlocked, and the license key you redeemed
- The pet's current position and direction (so it stays in place across tabs)

This data lives in your browser only. We do not have access to it. We
have no servers that store user data.

## What we send over the network

The only outbound network request the extension makes is to
`api.lemonsqueezy.com` when you redeem a premium license key. The request
contains only the license key itself, so Lemon Squeezy can confirm the
key is valid. We do not send your name, email, IP address, or any
identifying information to Lemon Squeezy beyond what your browser sends
automatically with any HTTPS request.

The extension does not contact any other server.

## What we do not do

- We do not collect, sell, or share personal information
- We do not run analytics, tracking, or telemetry
- We do not show ads or track ad clicks
- We do not have access to the websites you visit (the extension's
  content script runs locally in your browser to draw the pet — page
  content is never read or transmitted)
- We do not know who our users are

## Sound files

Sound effects bundled in the extension are local audio files. Playing
them does not make any network request.

## Permissions

The extension requests these Chrome permissions:

- `storage` — to remember your pet, settings, and license key on your device
- `tabs` — to know which tab is active so the pet's idle/sleep state works
- `alarms` — to run a once-a-minute timer that triggers the sleepy state
- `<all_urls>` — to inject the pet onto every webpage so it follows you
  around (you can disable per-site or globally in the popup)
- `https://api.lemonsqueezy.com/*` — to validate license keys when you
  redeem premium

## Children's privacy

The extension does not knowingly collect data from anyone, including
children. If you are a parent or guardian and have concerns, you can
remove the extension at any time from `chrome://extensions/`.

## Changes to this policy

If this policy changes meaningfully, the updated version will be posted
at this URL with a new "Last updated" date.

## Contact

For questions about this privacy policy or the extension, email:
**[milan290496@gmail.com]**
