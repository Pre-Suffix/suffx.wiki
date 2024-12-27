# ⭐ Starboard
ℹ️ *Note: Parts of this feature can only be used if you have Administrator privileges*

This feature enables messages the server's community considers of utmost quality to be saved on a special board.

## Commands

🚫 Admin only commands
- `/starboard enable` Enables the starboard, with specified reaction count, reaction emoji and visibility role.
- `/starboard disable` Disables the starboard and deletes all previously starboarded messages from the bot's memory.
- `/starboard config reaction` Changes the message reaction used by users to send messages to the board.
- `/starboard config stars` Changes how many reactions a message needs to go to the board.
- `/starboard config visibilityrole` Changes the role used by the bot to check whether a message can go on the board or not.
- `/starboard emoji add` Adds a new emoji the bot will use on the board if a message surpasses a certain number of reactions.
- `/starboard emoji list` Lists all emojis the bot uses on the board.
- `/starboard emoji remove` Removes an emoji from the list the bot uses on the board.

✅ Non-admin commands
- `/starboard stats` Displays stats for the server's starboard.
- `/starboard random` Retrieves a random message that has gone to the server's board.

## How to use

To enable the starboard, run `/starboard enable`, specifying the channel to be used as the board. If you so please, you can also set how many reactions are needed to go on the board (default 5), what emoji will be used in message reactions (default ⭐), and what role will be used to check whether or not a message can go on the board (default @everyone).

The role used as the "visibility role" will be used to check in what channels a message can go on the board, wherein if the role selected can see the channel, a message there can be starboarded.

If you wish to change any of the settings originally set when the starboard was enabled, use any of the `/starboard config` subcommands.

Once on the starboard, the bot will use an emoji in the message, which can be changed depending on how many reactions a message got to highlight especially good messages. In order to change what emojis the bot will use, you can use the `/starboard emoji` subcommands.

To disable the starboard, use the `/starboard disable` command, however, be careful when using this command as it deletes from the bot's memory all previously starboarded messages, meaning if you choose to re-enable the starboard, the bot will no longer edit messages already on the starboard, only new ones.