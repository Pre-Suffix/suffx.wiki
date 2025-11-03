# 🎖️ XP system

This feature allows users to gather XP every time they send a message.

## Commands

- `/xp` Retrieves the XP, Level and server rank for a specified user.
- `/leaderboard` Retrieves the leaderboard for the server.

## How to use

This feature is always enabled, and will reward any user that sends a message with a random value between 10 and 20 of XP, doubling that value if it's a weekend. However, to avoid XP farming, there's a 15 second cool down between messages that can give out XP.

Levels are calculated with the following formula:

$$\max{(\lfloor\dfrac{\log(xp / 1000)}{\log(1.1)}\rfloor, -1)} + 1$$

For server admins who want to reward users that have sent a lot of messages, you can use the [level roles system](https://github.com/Pre-Suffix/suffx/wiki/Level%20Roles) to automatically give out roles based on a user's level.