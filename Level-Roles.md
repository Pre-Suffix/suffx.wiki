# 🌟 Level Roles
ℹ️ *Note: This command can only be used by users with Administrator priviliges*

This feature allows the bot to automatically give out roles based on the XP system.

## Requirements

For this feature to work, the bot needs the `Manage roles` permission, and the role to give out must be lower on the server's role list than the bot's highest role.

## Commands

- `/levelrole add` Adds a new role to the level role list.
- `/levelrole list` Lists all roles in the level role list.
- `/levelrole remove` Removes a role from the level role list.

## How to use

In order to add a new level role, use the `/levelrole add` command, specifying the level a user needs to get this role, and the role to give out. (Ex: `/levelrole add level:5 role:@Member` will give the @Member role to any user who passes Level 5 on the [XP system](https://github.com/Pre-Suffix/suffx/wiki/XP%20system))

To see all roles the bot is currently giving out, use the `/levelrole list` command.

If you wish to remove a role from the list, use the `/levelrole remove` command, specifying the role you want to remove.