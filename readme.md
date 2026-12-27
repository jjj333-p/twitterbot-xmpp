# twitterbot-xmpp

An XMPP bot that watches chats for `https://x.com/*/status/...` links as well as Youtube video urls, and replies with an appropriate chat preview.

- Supports direct MUC invites
- Persists invited rooms to `login.json`

![Twitter Demo](./demo-screenshots/twitter_example.webp)
![Youtube Demo](./demo-screenshots/yt_example.webp)

## Configuration

Create a `login.json` file in the project root:
```json
{
  "jid": "bot@example.com",
  "password": "your-xmpp-password",
  "displayname": "twitterbot",
  "rooms": [
    "room@conference.example.com"
  ],
  "twitter_prefix": "https://api.fxtwitter.com/v2/status/"
}
```
### `login.json` parameters

| Parameter        | Required | Description                                       |
|------------------|----------|---------------------------------------------------|
| `jid`            | Yes      | The XMPP account JID used by the bot.             |
| `password`       | Yes      | Password for the XMPP account.                    |
| `displayname`    | Yes      | Nickname used when joining MUC rooms.             |
| `rooms`          | Yes      | List of MUC room JIDs to join on startup.         |
| `twitter_prefix` | Yes      | URL prefix used to fetch tweet JSON by tweet ID.  |

## Running

Install dependencies, then run:
```bash
python main.py
```
## Public Instance

A public instance is available and can be invited to your XMPP MUC:
```text
twitterbot@pain.agency
```