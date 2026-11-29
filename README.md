💜 Ishita Music

A Telegram music bot that plays songs into group voice chats. The bot, playback engine and downloader all run in a single process, so there is no separate playback API to host. Songs are found and downloaded with "yt-dlp" (https://github.com/yt-dlp/yt-dlp).

<p align="center">
  <img src="internal/assets/dp-1.jpg" alt="Ishita Music" width="320">
</p><p align="center">
  <b>Enjoy Music in Telegram Voice Chats 🎧</b>
</p>✨ Features

- Play from YouTube by name or link
- Player card with a live progress bar and Skip, Pause, Resume and Stop buttons
- Queue, skip, clear, and pre-download of the next queued song
- Personal playlists (needs MongoDB)
- Group tools: ban, unban, kick, mute, unmute and timed mute
- "/clone": users can run their own copy of the bot from a BotFather token (needs MongoDB and a webhook)
- Works behind a webhook, or with plain polling when you have no public address
- No secrets or private services baked in. Everything comes from environment variables

🎵 How it works

Telegram bot handles commands, while a normal Telegram user account (assistant) joins the group's voice chat and streams the audio.

🛠 What you need

Thing| Where to get it
"BOT_TOKEN"| "@BotFather" (https://t.me/BotFather)
"API_ID", "API_HASH"| "my.telegram.org" (https://my.telegram.org) → API development tools
"ASSISTANT_SESSION"| Pyrogram (Kurigram) session string
Docker| To build and run it

Optional: "MONGO_URI", "OWNER_ID", "WEBHOOK_URL", and YouTube cookies.

🚀 Run it

git clone https://github.com/ishitakal07-exe/Ishita-music.git
cd Ishita-music
cp .env.example .env
docker compose up --build

With "WEBHOOK_URL" empty the bot polls Telegram. With a public HTTPS address set "WEBHOOK_URL=https://your-host/webhook".

🍪 YouTube cookies

YouTube sometimes refuses downloads from server addresses. Cookies can be supplied using:

- "COOKIES" — cookie text as an environment variable
- "COOKIES_FILE" — path to a cookie file

Never commit cookies or session strings.

⚙️ Settings

All settings are environment variables. See ".env.example" for the full list.

Variable| Meaning
"BOT_TOKEN"| Telegram bot token
"API_ID", "API_HASH"| Telegram API credentials
"ASSISTANT_SESSION"| Assistant account session
"OWNER_ID"| Your Telegram user ID
"WEBHOOK_URL"| Public webhook URL; empty means polling
"PORT"| Server port
"MONGO_URI", "MONGO_DB"| Database for playlists, premium, broadcast and clones
"COOKIES", "COOKIES_FILE"| YouTube cookies
"YTDLP_ARGS"| Extra yt-dlp arguments
"CACHE_MAX_MB"| Audio cache limit
"ASSISTANT_NAME"| Assistant display name
"COMMUNITY_URL", "SUPPORT_URL", "UPDATES_URL", "GITHUB_URL"| Bot links
"PROMO_ENABLED"| Enable promotional messages

📜 Commands

Everyone: "/play", "/queue", "/skip", "/pause", "/resume", "/stop", "/clear", "/playlist", "/ping", "/help", "/start", "/clone", "/unclone"

Group admins: "/ban", "/unban", "/kick", "/mute", "/unmute", "/tmute"

Owner: "/broadcast", "/bstatus", "/bcancel", "/live", "/clones", "/resetclones", "/prime"

🤖 Clone bots

The "/clone" command allows users to run their own bot using a bot token. MongoDB and webhook configuration are required.

📂 Layout

main.go, *.go          Bot commands, queue and UI
internal/telegram      Telegram Bot API client
internal/playrouter    Playback engine router
internal/playapi       Playback HTTP API
internal/core/ytdlp    Search and download
internal/core/playback  Playback system
internal/core/vc       Assistant account and voice chat
internal/store         MongoDB

⚠️ Limits

- One assistant account, so one voice chat per group
- Audio only; no video playback
- Sources depend on yt-dlp and YouTube availability

💜 Credits

Based on "KustMusic" (https://github.com/kustbots/kustmusic).

Thanks to the original developers for their work.

📄 License

MIT. See "LICENSE" (LICENSE).
