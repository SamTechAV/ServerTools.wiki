# ServerTools Game Modes

ServerTools provides convenient shortcut commands for changing game modes, making it easier for players and administrators to switch between different Minecraft game modes.

## Features

- Quick commands for changing to Creative, Survival, Adventure, and Spectator modes
- Customizable messages for game mode changes
- Permission-based access to different game modes

## Configuration

Game Mode settings can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  gameModeCommands: true

gamemode:
  gmcMessage: "<green>You are now in Creative mode."
  gmsMessage: "<green>You are now in Survival mode."
  gmspMessage: "<green>You are now in Spectator mode."
  gmaMessage: "<green>You are now in Adventure mode."
```

## Commands

- `/gmc` - Change to Creative mode
- `/gms` - Change to Survival mode
- `/gma` - Change to Adventure mode
- `/gmsp` - Change to Spectator mode

## Permissions

- `servertools.gamemode.creative` - Allows changing to Creative mode
- `servertools.gamemode.survival` - Allows changing to Survival mode
- `servertools.gamemode.adventure` - Allows changing to Adventure mode
- `servertools.gamemode.spectator` - Allows changing to Spectator mode
- `servertools.gamemode.*` - Allows access to all game mode commands

## Usage

1. To change your game mode:
   - Use the appropriate command for the desired game mode (e.g., `/gmc` for Creative)
   - If you have permission, your game mode will change, and you'll see a confirmation message

2. To change another player's game mode (requires additional permissions):
   - Use the command followed by the player's name (e.g., `/gmc PlayerName`)
   - The target player's game mode will change, and both you and the target player will be notified

## Notes

- Game mode changes may affect a player's abilities, inventory, and interaction with the world
- Some server areas or worlds may have restricted game modes, which could override these commands
- Administrators can use these commands to quickly switch players' game modes for various purposes (e.g., building, moderating)

For any issues or further customization, please refer to the main configuration file or contact your server administrator.