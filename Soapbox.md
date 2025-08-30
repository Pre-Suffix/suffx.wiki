# 🎙️ Soapbox
ℹ️ *Note: Some of these commands can only be used by users with Administrator priviliges*

## Overview

This feature allows the bot to automatically pick a user every once in a while, and give them exclusive rights over sending messages in a giving channel, or as the name suggests, turns a text channel on your server into a Soapbox, where anyone can step up and talk about whatever they want to the server's crowds.

## Requirements

For this feature to work, the bot needs the `Manage Roles` and `Manage Channels` permissions, and a channel to turn into the Soapbox.

## Dictionary

- Soapbox instance: Describes the instance of the bot's Soapbox system specific to your server.
- Soapbox session: The session during which each user gets one turn on the soapbox. After it's over, everyone comes back to speak once more.
- Soapbox round: The round in which one user is on the Soapbox, speaking.
- Eligibility: To give server admins more control over the users that can join the Soapbox, you can specify a role that the bot checks whether a user has or not before giving them rights to speak in the Soapbox.

## Commands

✅ Commands available to eligible users
- `/soapbox opt-in` Opts you in to join the Soapbox roster
- `/soapbox opt-out` Removes you from the Soapbox roster
- `/soapbox skip-round` Skips the current round if you were picked

🚫 Admin-only commands
- `/soapbox setup` Does the initial preparations for the soapbox instance. Can also be used to reset the instance.
- `/soapbox start` Starts the Soapbox instance, picking a new user or starting back from where you stopped.
- `/soapbox stop` Stops the Soapbox instance, and saves what user was talking for when it restarts.
- `/soapbox config duration` Changes the duration of each Soapbox round.
- `/soapbox config eligibility` Changes what role is used to determine whether or not a user is eligible.
- `/soapbox info registered` Reports back all users that are in the roster.
- `/soapbox info settings` Shows all settings of the Soapbox instance

<!-- TODO: guide on how to setup a soapbox instance -->