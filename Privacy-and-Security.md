# Privacy and Security

CrossChat has no server, no account and no telemetry. Everything runs on your PC and talks straight from it to the services you set up.

[SECURITY.md](https://github.com/RandyNorthrup/crosschat-obs/blob/main/SECURITY.md#what-leaves-your-pc) lists every connection it makes and what is sent.

## What stays on your PC

- **Settings, themes and chat history.** History is removed after 90 days, and you can turn it off.
- **Sign-ins for Twitch, Kick, Rumble and Discord,** encrypted for your account: with DPAPI on Windows, or under a key in your Keychain on a Mac or your desktop keyring on Linux. Linux with no keyring keeps no sign-ins at all.
- **OBS's WebSocket password.** CrossChat reads it from OBS's own settings file and doesn't copy it anywhere.

## Who it talks to

- The chat platforms you set up.
- decapi.me, as a fallback for the Twitch viewer count, with your channel name.
- 7TV, BetterTTV and FrankerFaceZ for emote pictures, unless you turn them off. They get your Twitch channel's public id.
- Google Fonts, only if a theme uses one.
- Discord, only if you connect a webhook.
- GitHub, once a day, only if you switch on the update notice. Nothing about you is sent.
- Microsoft or Google, only if you pick a read-aloud voice marked **Online**.

## The browser extension

- It asks for no Chrome permissions: no cookies, no tabs, no storage.
- It reads no logins, passwords or tokens.
- It talks only to CrossChat on your own PC.
- It types your replies into each site's own chat box, as the account already signed in.
- It acts only on the pages it needs, and reads nothing on any other TikTok page or any other part of Facebook or Instagram.
- It only moves and closes the windows CrossChat opened, never one of yours.

## Protection from other websites

- CrossChat listens on `127.0.0.1` and answers only under `127.0.0.1` or `localhost`, so a website can't reach it under another name.
- Other websites get nothing from it, not even the chat, and can't put the CrossChat window in a frame.
- Anything that does something, such as opening windows or going live, is refused when another website asks for it.
- Your own overlay pages run at their own address and get only the public chat.
- Chat text is never treated as code.

## The companion

- Port 4467 opens only after you pair a device, and only on a network Windows calls Private, or on your own Tailscale address if you switch that on.
- It answers paired devices only, and pairing codes are 6 digits, last 5 minutes and allow 5 tries.
- Use it on your home network only, and don't forward its port.

## Downloads

Every release is built by GitHub Actions from this repository's source. The Windows setup program is code-signed through Azure Artifact Signing, under the publisher name Randy Northrup. Every download has a checksum and a signed build provenance attestation. See [Check a download](Install#check-a-download).

## Report a problem

Please report security problems privately: [Report a vulnerability](https://github.com/RandyNorthrup/crosschat-obs/security/advisories/new). Don't open a public issue for them.
