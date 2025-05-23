# 🎵 Music

This feature allows the bot to broadcast music on a voice channel. <br>

## Commands

- `/music add` (alias: `/music play`) Adds a track to queue from a given query or link. Supports YouTube video and playlist links.
- `/music stop` (alias: `/music leave`) Stops playback, deletes the queue and leaves the voice channel.
- `/music loop` Changes what looping mode the session is using.
- `/music stats` Displays stats about the current music session.
- `/music queue` Displays the current music queue.
- `/music shuffle` Shuffles all upcoming tracks, but doesn't change the order of ones previously played.
- `/music nowplaying` Displays the music currently playing.
- `/music volume` Changes the volume music is being played at.
- `/music skip` Stops playback of current track and skips to any future track.
- `/music pause` Pauses playback.
- `/music resume` Resumes playback.
- `/music restart` Stops current song and restarts playback from the start of the queue.

## How to use

To start a music session, first join a voice channel the bot has access to and can speak in, and run `/music add` to add the first track. Your options for adding media are:
 - A direct link to a media file (eg. https://www.w3schools.com/JSREF/horse.ogg)
 - A link to a YouTube video (eg. https://www.youtube.com/watch?v=jNQXAC9IVRw)
 - A link to a YouTube playlist (eg. https://www.youtube.com/playlist?list=PLXKAG8g1Ls_Ax-SU7rCgyiGWjylB5NHL-)
 - Anything! (if your query doesn't correspond to any of the above, the bot will search YouTube and add to queue the first result it finds).

After you run the command, the bot might take a while depending on the internet connection of where the bot is hosted, but it will join your voice channel, add the track to the queue and start playing it. At which point, you can change the volume with `/music volume`, pause or resume playback with `/music pause` and `/music resume`, etc.

If you reach the end of the queue, and you haven't enabled looping with `/music loop`, the bot will give the user 60 seconds to add a new song to the queue, or it will leave the voice channel and delete the current queue. However, if looping is enabled, it will restart playback from the first song you gave it, and follow the same queue as before.

If at any point you forget what settings are currently active (such as volume or looping), you can run `/music stats` to see a summary of the current state of the music session.

After you're done listening to music, you can either run `/music stop`, wait for the queue to end (given that looping isn't enabled), or disconnect the bot from the voice channel. Any of these three will delete the current queue and make the bot available to start another music session.