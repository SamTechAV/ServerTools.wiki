# ServerTools Fly Command

The Fly Command in ServerTools allows players with the appropriate permissions to toggle their flight ability on and off, even in game modes that don't normally allow flying (like Survival).

## Features

- Toggle flight ability on and off
- Customizable messages for enabling and disabling flight
- Permission-based access to the fly command

## Configuration

The Fly Command can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  flyCommand: true

fly:
  playerOnly: "<red>This command can only be used by players!"
  noPermission: "<red>You don't have permission to use this command."
  enabled: "<green>Flight mode enabled."
  disabled: "<red>Flight mode disabled."
```

## Commands

- `/fly` - Toggle flight mode on or off

## Permissions

- `servertools.fly` - Allows use of the fly command (default: op)

## Usage

1. Toggling flight for yourself:
   - Use the `/fly` command to toggle your flight ability on or off
   - You'll receive a message confirming whether flight has been enabled or disabled

2. Toggling flight for another player (requires additional permissions):
   - Use `/fly <player>` to toggle flight for the specified player
   - Both you and the target player will be notified of the change

## Notes

- Flight ability granted by this command persists until toggled off or until the player logs out
- This command allows flight in Survival mode, which is not normally possible in vanilla Minecraft
- Some server areas or worlds may have flight restricted, which could override this command
- Be cautious when disabling flight while a player is in the air, as it may cause fall damage

## Potential Uses

- Creative building in Survival mode
- Server events or parkour courses
- Administrative tasks and moderation
- Exploring large builds or landscapes efficiently

For any issues or further customization, please refer to the main configuration file or contact your server administrator.