# T3zzY-music-Bot

| Command | What it does |
| --- | --- |
| `3!help` | Shows the command list (needs **Attach Files**) |
| `3!join` | Joins your voice channel |
| `3!p <song name, or a SoundCloud, YouTube or Spotify track link>` | Plays it, or adds it to the queue if a song is playing |
| `3!s` | Skips to the next song |
| `3!stop` | Stops the music and clears the queue, without leaving |
| `3!l` | Leaves the voice channel and clears the queue |
| `3!auto` | Turns autoplay of related songs on or off |
| `3!247` | Turns 24/7 on or off |

The bot posts in the chat of its voice channel when a song finishes, autoplay picks or fails, or it leaves or is
disconnected. Replies to commands go there too, all as embeds, so the bot needs **Embed Links**.

With 24/7 off, the bot leaves after 5 minutes with nothing playing. Settings reset when the bot
leaves or restarts.

Set the `BOT_TOKEN` variable and turn on **Message Content Intent** in the Discord Developer Portal.

A YouTube link plays that video's audio. Song names and Spotify links are searched on YouTube, since
Spotify's own audio is protected. If YouTube refuses, the bot plays a SoundCloud match and says so.

Railway builds the bot from the `Dockerfile`. To run it on your own computer, install
[yt-dlp](https://github.com/yt-dlp/yt-dlp) and Node 22.12 or newer, then `npm install && npm start`.
