# Platforms

| | Read chat | Reply | Moderate | Viewer count | Alerts |
|---|:-:|:-:|---|:-:|---|
| **Twitch** | ✅ | ✅ once connected | delete, timeout, ban, unban | ✅ | subs, resubs, gifts, raids, cheers |
| **YouTube** | ✅ | ✅ | remove, 5-minute timeout, hide user | ✅ | Super Chats, Super Stickers, members, gifted memberships |
| **Kick** | ✅ | ✅ once connected | delete, timeout, ban, unban | ✅ | subs, gifts, hosts |
| **X** | ✅ | ✅ | none | ✅ | none |
| **TikTok LIVE** | ✅ your own LIVE page | ✅ | in TikTok | ✅ | gifts, follows, shares; likes and joins if you turn them on |
| **Facebook Live** | ✅ Live Producer | ✅ | delete; the rest in Facebook | ✅ | none |
| **Instagram Live** | ✅ Live producer | ✅ | in Instagram | ✅ | none |
| **Rumble** | ✅ official API | ✅ | delete, mute 5 minutes, for the stream, or forever | ✅ | Rants, subs, gifted subs |

Set channels in **Settings → Channels & options**. Replies on every platform except Twitch and Kick go through the [browser extension](Install#add-the-browser-extension), as the account signed in to your browser.

## Twitch

Set your channel, and chat is read right away. To reply and moderate:

1. Settings → Connections → **Connect Twitch**.
2. Go to **twitch.tv/activate** and enter the code shown, signed in as the streamer or a moderator.

Twitch replies and moderation then work from every paired device. Replies are threaded when you answer one person.

Timeouts: 10 minutes, 1 hour, or any length up to 14 days.

### Showing other platforms' chat on Twitch

Twitch's written simulcasting rules still say not to show other platforms' chat on a Twitch stream. In February 2026 Twitch's CEO said Twitch won't take enforcement action against creators for showing combined chat. Until the written rules change, the choice is yours. To show Twitch chat only on stream, set `"overlay": {"platforms": ["twitch"]}` in [config.json](Settings#configjson), or add `?platforms=twitch` to one source. Reading every chat in the CrossChat window yourself is fine either way.

## YouTube

Set your `@handle` or channel link. Chat shows up once you are live. Replies and moderation go through the extension, so stay signed in to YouTube in the same browser, and keep the CrossChat window open.

The signed-in account must own the channel or moderate it. YouTube offers moderation only on its own chat page, so CrossChat opens YouTube's chat pop-out for your live in a background tab and closes it when the live is over.

CrossChat finds your live on your channel's public live page, which doesn't list unlisted lives. An unlisted live's chat doesn't show up.

## Kick

Set your channel, and chat is read right away. To reply and moderate:

1. Settings → Connections → **Connect Kick**.
2. A kick.com tab opens. Sign in as the streamer and approve CrossChat.

Timeouts: 10 minutes, 1 hour, or any length up to 7 days, in whole minutes.

## X Live

X has no stream key that starts a livestream by itself: someone has to press **Go Live** on X Live Studio. CrossChat does it for you. You need X Premium with access to [X Live Studio](https://studio.x.com/live).

1. In X Live Studio, create a source. CrossChat expects it to be called **OBS**; change **Source name on X** in Settings if yours has another name. Send your video to it with your multistream setup.
2. Turn on **X livestreams** in Settings.
3. When your stream starts, CrossChat waits a few seconds, opens Live Studio next to the chat window, and the extension checks the source shows **Connected**, fills in the title, sets the audience to **Public**, and presses **Go Live**.
4. A banner at the top of the X page shows each step. The chat window says **X: live.**, or where it stopped.
5. When your stream stops, the X livestream ends about 15 seconds later, so a quick stop and start doesn't end it.

The extension acts only in the two minutes after CrossChat asks it to, so opening or reloading the X page yourself never starts a stream.

**To rehearse:** **Test X** fills in the form without pressing Go Live. `control.py x-private` goes live visible to you only.

To start X yourself instead, turn off **Go live on X by itself** and use **Go live on X** when you want it.

## TikTok LIVE

TikTok has no public chat API. CrossChat reads your own LIVE page in your own browser and uses no outside service. TikTok lets accounts go LIVE from 1,000 followers.

1. Set your `@name` in Settings.
2. Stay signed in to TikTok in the browser with the extension.
3. When your stream starts, CrossChat opens your own LIVE page in a small window under the chat window. Keep it open while you stream.

Replies are up to 150 characters. Moderate TikTok chat in TikTok itself.

What becomes an alert:

- **Gifts** show the gift's name and how many, such as "Rose ×5". A combo counts as one alert with its final count.
- **Follows** show once a stream per viewer, and **shares** at most once a minute per viewer.
- **Likes** are added up per viewer and shown once they stop. They stay off the on-stream alerts unless you turn them on in the Theme Studio, and are never read aloud automatically.
- **Joins** are off. Turn on Settings → Filters → **Show who joins your TikTok LIVE** to see them.

Only rows TikTok itself marks as gifts, follows and the like count. A viewer who types "followed the host" can't fake an alert.

## Facebook Live

Turn on **Facebook Live** in Settings. When your stream starts, CrossChat opens Facebook's **Live Producer**, where you press Go live as usual. The extension passes on the comments and types your replies into the comment box, as you.

To delete a comment, open its menu in the CrossChat window and choose **Delete comment**. Hiding comments and banning people are done in Facebook itself.

## Instagram Live

Instagram takes a stream through its **Live producer** on instagram.com (**Create → Live video**), which gives you a stream URL and key.

1. Turn on **Instagram Live** in Settings, and stay signed in to Instagram in the browser with the extension.
2. In the Live producer, use a **persistent stream key** (**Manage Persistent Key**) in your streaming app, so the same key works every time.
3. When your stream starts, CrossChat opens instagram.com in a small window. Open **Create → Live video** there, add a title, pick the audience, press **Next**, and press **Go live** once the preview shows.

Start the live in the window CrossChat opens. To rehearse, pick the **Practice** audience, which only you can see. Moderate Instagram comments in Instagram itself.

## Rumble

1. In Settings → Connections → Rumble, paste your **Live Stream API URL** from [rumble.com/account/livestream-api](https://rumble.com/account/livestream-api). CrossChat keeps it encrypted on this PC.
2. Sign in to Rumble in the browser with the extension.
3. When your Rumble live starts, CrossChat opens Rumble's chat window for it. Keep it open while you're live.

A Rumble message's menu has **Delete message**, **Mute 5 minutes**, **Mute for this stream** and **Mute forever**. Unmute people under **Muted users** in Rumble's chat. The extension never presses Rumble's Rant button.

## Discord

Discord isn't a chat CrossChat reads, but it can post there while you're live. See [Discord](Discord).
