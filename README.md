[Uploading README.md…]()
# safe.

A small, free Chrome extension that checks a link when you point at it, before you click.

No account. No ads. No analytics. No server of its own.

> **Early version.** safe. reduces risk but cannot catch everything. "No known threats" is not a guarantee.

## What it does

Hover over a link, or focus it with the keyboard, and a small card shows one of four results:

| Result | Meaning |
|---|---|
| **No known threats** | No enabled threat list contains the link, and no warning signs were found. |
| **Suspicious** | The address has warning signs, such as a look-alike of a well-known brand, a bare IP address, or link text that shows one site while the link goes to another. |
| **Dangerous** | The link's site appears on a threat list of known phishing or malware sites. |
| **Unknown** | safe. could not verify the link, for example a shortened link or a threat list that has not loaded. |

Only a threat-list match can produce "Dangerous". Local checks alone can only say "Suspicious".

## Install

1. Download `safe-store-upload.zip` from the [latest release](../../releases/latest) and unzip it.
2. Open `chrome://extensions` in Chrome (version 120 or newer) and turn on **Developer mode**.
3. Click **Load unpacked** and choose the unzipped folder.
4. On the welcome page, read the explanation, click **Agree and allow website access**, and accept Chrome's prompt.
5. Open the safe. toolbar icon, then Preferences → Privacy, and check that the threat lists show entries.

Updates are manual for now: download the new release, replace the folder, and click reload on `chrome://extensions`.

## Privacy

- Threat lists are downloaded to your device, so the links you hover are **not** sent anywhere.
- Optional: Google Safe Browsing with your own API key. If you switch it on, short fingerprints (hash prefixes) of the address are sent to Google, along with your key and IP address.
- safe. never opens or downloads the links it checks.
- Activity history is saved only on your device. By default it keeps warnings only, for 7 days, with query strings removed. You can turn it off or clear it.
- You can pause protection or revoke website access at any time.

Full details: [privacy policy](https://dasecretdev.github.io/safe/)

## Threat sources

- [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database) (MIT)
- [URLhaus](https://urlhaus.abuse.ch/) via [malware-filter](https://gitlab.com/malware-filter/urlhaus-filter) (CC0)
- [Google Safe Browsing](https://developers.google.com/safe-browsing) (optional, subject to Google's terms)

## Limits

- Lists match whole site names, not individual pages. A bad page on a legitimate site can be missed.
- Shortened links are not expanded, so their destination stays unchecked.
- Look-alike detection uses a small hand-picked list of brands. Expect some misses and some false alarms.
- Only links are checked, not buttons that navigate by script, typed addresses or QR codes.
- It warns but does not block clicks.

## Build from source

    npm install
    npm test
    npm run build

The build outputs to `dist/`. The prebuilt version in the releases was made with the fallback script `tooling/build-offline.mjs`, not Vite. `npm run build` has not been run yet. If it fails, please open an issue.

Code layout: `src/engine` (URL analysis, no browser code), `src/providers` (threat sources), `src/background` (service worker), `src/content` (hover card), `src/popup`, `src/options` and `src/onboarding` (React pages).

## Contact

secrectdev, dasecretdeveloper@gmail.com

## Licence

MIT. See `LICENSE`. Third-party notices are in `public/THIRD_PARTY_NOTICES.txt`.
