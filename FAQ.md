# FAQ

## Is it free?

Yes. CrossChat is free and open source, under the [MIT License](https://github.com/RandyNorthrup/crosschat-obs/blob/main/LICENSE).

## Do I need an account?

No. CrossChat has no account and no server of its own. To reply or moderate, you use your own accounts on each platform.

## Does CrossChat send my video anywhere?

No. Your streaming app does that. To reach several platforms at once, use what you already use for that, such as the [obs-multi-rtmp](https://github.com/sorayuki/obs-multi-rtmp) plugin or a restreaming service.

## Does it work with Streamlabs, XSplit or vMix?

The on-stream widgets are ordinary web pages, so an app that can show one should work. OBS and Streamlabs Desktop are the ones tested. Following Streamlabs Desktop, and a Start stream button for other apps, arrive with the first release after 1.8.0. See [Streaming Apps](Streaming-Apps) and [Known Limits](Known-Limits#streaming-apps).

## Do I need the browser extension?

Reading chat and the on-stream widgets work without it. Replying on YouTube, X, TikTok, Facebook, Instagram and Rumble, and X Live, need it. Twitch and Kick replies go through their official APIs and don't use it.

## Which browsers work?

Chrome or Edge. On a Mac also Chromium, and on Linux also Chromium and Brave. It must be the browser you are signed in to your platforms with.

## Can I see chat without going live?

Yes. **Try the demo** shows made-up chat, and nothing is posted anywhere. See [Quick Start](Quick-Start).

## Can I hide which platform a message came from?

Yes, from the first release after 1.8.0: **Hide every platform** in the Theme Studio. See [Themes and Logos](Themes-and-Logos#your-own-logos-and-names). In 1.8.0, you can already set **Show the platform as** to *Nothing* under *Platform tags*.

## Can I use my own logos?

Yes, from the first release after 1.8.0: one for every platform, or one per platform. See [Themes and Logos](Themes-and-Logos#your-own-logos-and-names).

## Am I allowed to show other platforms' chat on Twitch?

See [Showing other platforms' chat on Twitch](Platforms#showing-other-platforms-chat-on-twitch). You can show Twitch chat only on stream and still read everything in the CrossChat window.

## Can a viewer's message run code or fake an alert?

No. Chat text is only ever shown as text, and only rows a platform itself marks as gifts or follows count as alerts.

## Can moderators use it?

A moderator can pair a second PC or phone and work from there. See [Phone and Second PC](Phone-and-Second-PC). Twitch can also be connected with a moderator's account.

## How do I keep my settings when I update?

Run the newer download. It keeps your settings, themes, sign-ins and chat history. Then reload the extension. See [Update](Install#update).

## Why does it say "OBS" when I don't use OBS?

CrossChat began as a companion for OBS, and the 1.8.0 release still assumes it in places. The next release uses neutral wording.
