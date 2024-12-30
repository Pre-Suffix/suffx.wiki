# 🎵 Music

This feature allows the bot to broadcast music on a voice channel. <br>

**ℹ️ NOTE:** If possible, always use `/music play youtube`. The other two options are prone to a bug where the music will stop playing before it's over. If you feel like you can fix this issue, feel free to fork the project and submit a pull request.

## Commands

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

## How to use

To start a music session, first join a voice channel the bot has access to and can speak in, and run `/music join`. This command makes the bot join the voice channel you're in and prepares itself to play music.

At this point, the bot is waiting for you to add the first music in the queue, which you do with the `/music play` command. They each do the following: 
 - `/music play file` requires you to attach a music file to the command (such as a .mp3 file). 
 - `/music play url` requires you to give the bot a valid URL to a music file (such as https://audio.ngfiles.com/467000/467339_At_the_Speed_of_Light_FINA.mp3).
 - `/music play youtube` requires you to give the bot either a URL to a YouTube video, or a search query. If you give the bot a search query, it'll get the video which is the first result if you search that on YouTube.
 - `/music play playlist` takes in the URL to a YouTube playlist (or a video in a playlist) and adds all videos from the playlist to the queue.

After you run one of these commands, the bot might take a while depending on the internet connection of where the bot is hosted, but it will add the track to the queue and start playing it. At which point, you can change the volume with `/music setvolume`, pause or resume playback with `/music pause` and `/music resume`, etc.

If you reach the end of the queue, and you haven't enabled queue looping with `/music loop enable`, the bot will give the user 60 seconds to add a new song to the queue, or it will leave the voice channel and delete the current queue. However, if looping is enabled, it will restart playback from the first song you gave it, and follow the same queue as before.

If at any point you forget what settings are currently active (such as volume or looping), you can run `/music stats` to see a summary of the current state of the music session.

After you're done listening to music, you can either run `/music leave`, wait for the queue to end (given that looping isn't enabled), or disconnect the bot from the voice channel. Any of these three will delete the current queue and make the bot available to start another music session.