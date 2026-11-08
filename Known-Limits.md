# Known Limits

What has and hasn't been tested, in short. The full detail is in the README's [Known limits](https://github.com/RandyNorthrup/crosschat-obs#known-limits).

## Pages that can change

CrossChat reads **X Live Studio, TikTok LIVE, Facebook Live Producer and Instagram's Live producer** from their own pages, so a redesign by one of them can break that part until CrossChat is updated.

## Systems

- **Windows:** tested with OBS 33.0.1, on every change.
- **Mac:** tested with OBS 33.0.1 on Intel Macs and, on every change, an Apple-silicon Mac. Tailscale is Windows and Linux only.
- **Linux:** tested on Ubuntu 25.10 and, on every change, 24.04, on virtual displays with Google Chrome. Not seen yet on a desktop someone sits at. Other distributions and other browsers are untested.

## Streaming apps

**Next release:** Streamlabs Desktop was tested on Windows with version 1.21.9, signed out, streaming to a private receiver on the same PC. CrossChat found it, followed a real stream from start to stop, the chat feed showed in its Browser Source and in the video it sent, and CrossChat closed when it closed. The other three widgets in its Browser Source, its Mac version, and going live to a real platform through it, aren't tested yet.

**Other apps** (XSplit, vMix, Meld Studio and the rest) haven't been tested. They use the **Start stream** button, so CrossChat only knows what you tell it. The widgets are ordinary web pages, so an app that can show one should work.

## Platforms

| Platform | What to know |
|---|---|
| **Twitch** | Delete, timeout, ban and unban tested live with a second account |
| **YouTube** | Remove, timeout and hide user tested live. Unlisted lives aren't found. YouTube still shows a removed message to the person who wrote it |
| **Kick** | Delete, timeout, ban and unban tested live. Kick alerts haven't been checked against a real Kick stream yet |
| **X** | Needs X Premium |
| **TikTok** | Gift, follow, share and join rows checked against a real public LIVE. The whole path hasn't run on a streamer's own LIVE yet |
| **Facebook** | Built and tested on a real "Only me" live. Deleting someone else's comment tested live |
| **Instagram** | Reading comments built against a real Practice live. Replies were tested on a copy of that page, not yet on a real live. It recognises things by Instagram's English labels |
| **Rumble** | CrossChat asks every 5 seconds and gets the latest 50 messages, so a very busy chat can miss lines. Replies and delete tested on the streamer's own message. Moderating someone else hasn't been seen working yet |

## The companion

It uses plain `http` on your home network. Don't forward its port. For away from home, use [Tailscale](Phone-and-Second-PC#away-from-home-with-tailscale).

Found something that works or doesn't? [Tell us in Issues](https://github.com/RandyNorthrup/crosschat-obs/issues).
