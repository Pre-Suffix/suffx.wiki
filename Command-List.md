# 📗 Command List

A list with all currently available commands in the bot

## 🚫 Admin

- [`/autorole`](https://github.com/Pre-Suffix/suffx/wiki/Autorole)
    - `/autorole add` Adds a new role to the autorole list.
    - `/autorole list` Lists all roles in the autorole list.
    - `/autorole remove` Removes a role from the autorole list.
- [`/keeproles`](https://github.com/Pre-Suffix/suffx/wiki/Rolekeeping)
    - `/keeproles enable` Enables the rolekeeping feature.
    - `/keeproles disable` Disables the rolekeeping feature.
- [`/levelrole`](https://github.com/Pre-Suffix/suffx/wiki/Level%20Roles)
    - `/levelrole add` Adds a new role to the level role list.
    - `/levelrole list` Lists all roles in the level role list.
    - `/levelrole remove` Removes a role from the level role list.
- [`/logging`](https://github.com/Pre-Suffix/suffx/wiki/Message%20logging)
    - `/logging enable` Enables message logging, making the bot start logging message deletions and edits on a specified channel.
    - `/logging disable` Disables message logging.
- [`/starboard`](https://github.com/Pre-Suffix/suffx/wiki/Starboard)
    - `/starboard enable` Enables the starboard, with specified reaction count, reaction emoji and visibility role.
    - `/starboard disable` Disables the starboard and deletes all previously starboarded messages from the bot's memory.
    - `/starboard config`
        - `/starboard config reaction` Changes the message reaction used by users to send messages to the board.
        - `/starboard config stars` Changes how many reactions a message needs to go to the board.
        - `/starboard config visibilityrole` Changes the role used by the bot to check whether a message can go on the board or not.
    - `/starboard emoji`
        - `/starboard emoji add` Adds a new emoji the bot will use on the board if a message surpasses a certain number of reactions.
        - `/starboard emoji list` Lists all emojis the bot uses on the board.
        - `/starboard emoji remove` Removes an emoji from the list the bot uses on the board.

## 🎖️ XP system

- `/leaderboard` Retrieves the leaderboard for the server.
- `/xp` Retrieves the XP, Level and server rank for a specified user.

## 💬 Chat

- [`/chat`](https://github.com/Pre-Suffix/suffx/wiki/Chat)
    - `/chat send` Allows you to start a conversation with the bot and engage with it through multiple commands.
    - `/chat end` Ends and saves a conversation you started using the command above.
    - `/chat fetch` Fetches all previous conversations you had with the bot, and allows you to save any specific one.
    - `/chat sendonce` Same as `/chat send`, but doesn't save your conversation.
    - `/chat completion` Uses old-style GPT completion instead of ChatGPT (This command is also available as `.ai`).

## 😄 Fun

- `/inspireme`
    - `/inspireme image` Uses the Inspirobot API to get you a very inspiring image.
    - `/inspireme quote` Uses the Inspirobot API to get you a very inspiring quote.
- [`/starboard`](https://github.com/Pre-Suffix/suffx/wiki/Starboard)
    - `/starboard stats` Displays stats for the server's starboard.
    - `/starboard random` Retrieves a random message that has gone to the server's board.
- `/strokeit` Turns any text input into a messily-typed version.

## 🎵 Music

- [`/music`](https://github.com/Pre-Suffix/suffx/wiki/Music)
    - `/music join` Joins a voice channel the user is in.
    - `/music play`
        - `/music play file` Adds or plays a song from a file the user sends.
        - `/music play url` Adds or plays a song from an URL
        - `/music play youtube` Adds or plays a song from a YouTube video.
        - `/music play playlist` Adds all videos from a YouTube playlist to the queue.
    - `/music loop`
        - `/music loop enable` Enables the queue to loop once it reaches the end.
        - `/music loop disable` Disables the functionality above.
    - `/music stats` Displays stats about the current music session.
    - `/music queue` Displays the current music queue.
    - `/music shuffle` Shuffles all upcoming tracks, but doesn't change the order of ones previously played.
    - `/music nowplaying` Displays the music currently playing.
    - `/music setvolume` Changes the volume music is being played at.
    - `/music skip` Skips the current track
    - `/music pause` Pauses bot playback.
    - `/music resume` Resumes bot playback.
    - `/music restart` Stops current song and restarts playback from the start of the queue.
    - `/music leave` Makes the bot leave the voice channel and deletes the queue.

## ℹ️ User, Server & Bot

- `/avatar` Retrieves a user's default avatar, and server avatar if available.
- `/serverinfo` Retrieves some general information about the server.
- `/userinfo` Retrieves info about a user.
- `/ping` Pong! Retrieves latency of the bot and Discord.
- `/version` Retrieves bot version and changelog.

## 🧪 Miscellaneous

- `/flipacoin` Flips a coin.
- `/metar` Retrieves the METAR report for any given airport.
- `/roll` Rolls a N-sided dice.
- [`/timer`](https://github.com/Pre-Suffix/suffx/wiki/Timer)
    - `/timer set` Creates a new timer, with a given duration and, if you wish, a reminder.
    - `/timer list` Lists all upcoming timers
- [`/wolfram`](https://github.com/Pre-Suffix/suffx/wiki/Wolfram) Asks Wolfram something, given a query.