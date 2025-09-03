# NOTE: This system has been removed since 1.4b245. This page is just here for legacy purposes, and is not valid with the most up-to-date versions of the bot.


***

# 💬 Chat

This feature uses OpenAI's ChatGPT to enable conversations with the bot.

## Commands

- `/chat send` Allows you to start a conversation with the bot and engage with it through multiple commands.
- `/chat end` Ends and saves a conversation you started using the command above.
- `/chat fetch` Fetches all previous conversations you had with the bot, and allows you to save any specific one.
- `/chat sendonce` Same as `/chat send`, but doesn't save your conversation.
- `/chat completion` Uses old-style GPT completion instead of ChatGPT (This command is also available as `.ai`).

## How to use

You can start a conversation using `/chat send`, sending your first message and if you so wish, instructions on how the bot should behave. To send any following messages, just use the same command, and the bot will have the previous 5 messages you sent as context for your conversation.

Whenever you want, you can stop a conversation using `/chat end`, and the bot will archive it for retrieval at a later date with the `/chat fetch` command.

If you do not wish to start a persistent conversation, you may use either the `/chat sendonce` or `/chat completion` commands, with the former using ChatGPT and the latter using old-style GPT completion.