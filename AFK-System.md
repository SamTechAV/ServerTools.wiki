# ServerTools AFK System

The AFK (Away From Keyboard) System in ServerTools allows players to indicate when they're not actively playing and automatically detects inactivity.

## Features

- Manual AFK toggling
- Automatic AFK detection based on inactivity
- Customizable AFK messages
- AFK status display in tab list or above player's head (if configured)

## Configuration

The AFK System can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  afk: true

afk:
  auto-afk: true
  auto-afk-time: 300 # Time in seconds before a player is set to AFK automatically
  messages:
    afk-enabled: "<yellow>You are now AFK."
    afk-disabled: "<yellow>You are no longer AFK."
    player-afk: "<yellow>%player_name% is now AFK."
    player-returned: "<yellow>%player_name% is no longer AFK."
```

## Commands

- `/afk` - Toggle AFK status manually

## Permissions

- `servertools.afk` - Allows use of the AFK command and features (default: true)

## Usage

1. Manual AFK:
   - Use the `/afk` command to toggle your AFK status on or off
   - Other players will be notified of your status change

2. Automatic AFK:
   - If enabled, players will automatically be set to AFK after the configured time of inactivity
   - Moving, interacting, or chatting will automatically remove the AFK status

3. AFK Indicators:
   - AFK players may have a prefix in the tab list or a tag above their head (depending on server configuration)
   - This helps other players know who is currently away from their keyboard

## Notes

- AFK players may be exempt from certain server events or mini-games, depending on other plugin configurations
- Server administrators can use the AFK system to manage server resources, as AFK players might be handled differently by performance optimization plugins

For any issues or further customization, please refer to the main configuration file or contact your server administrator.