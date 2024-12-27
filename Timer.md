# ⏰ Timer/Reminder

This feature allows you to set timers to remind you of something.

## Commands

ℹ️ *Note: The non-slash command equivalent of this command still works (`.timer` or `.reminder`)*
- `/timer set` Creates a new timer, with a given duration and, if you wish, a reminder.
- `/timer list` Lists all upcoming timers

## How to use

To set a timer, use `/timer set`, specifying the duration until the timer goes off. If you want to, you can also set a reminder in this command, which the bot will send when the timer goes off.

Normally, when a timer goes off the bot will send a message in the channel you ran the command, pinging you, however you can set the "dm" flag to True when creating a new timer, and in that case the bot will remind you via a Direct Message instead.

You can see all upcoming timers the bot has saved using the `/timer list` command, with associated reminders if there are any.