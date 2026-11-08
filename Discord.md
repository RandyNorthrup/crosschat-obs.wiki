# Discord

CrossChat can post to one channel of your Discord server while you're live. It only posts: nothing is read from Discord, and there is no bot and no sign-in.

## Set it up

1. In Discord: **Server Settings → Integrations → Webhooks → New Webhook**. Pick the channel, then **Copy Webhook URL**.
2. In CrossChat: Settings → Connections → Discord, paste it and press **Connect Discord**. CrossChat checks it with Discord and keeps it encrypted on this PC. It's never shown again.
3. Pick what goes there:
   - a going-live notice, with links to your channels;
   - the messages you show on stream;
   - all chat, which is off at first.
4. **Send a test post** checks the channel.

## What gets posted

Only what viewers already see on stream, and never messages your filters hid.

- Chat can't ping anyone there, `@everyone` included.
- Links in chat show as text that can't be clicked.
- Posts are at least 2 seconds apart, chat lines are grouped into one post, and CrossChat waits whenever Discord asks it to.
- Nothing is posted during a test stream to your own PC.
