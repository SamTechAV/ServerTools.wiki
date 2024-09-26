# ServerTools Permissions

This page lists all permissions used by ServerTools, organized by category.

## Game Mode Permissions
- `servertools.gamemode.*`: Allows access to all gamemode commands
  - `servertools.gamemode.creative`: Allows changing to creative mode (default: op)
  - `servertools.gamemode.survival`: Allows changing to survival mode (default: op)
  - `servertools.gamemode.spectator`: Allows changing to spectator mode (default: op)
  - `servertools.gamemode.adventure`: Allows changing to adventure mode (default: op)

## Teleportation (TPA) Permissions
- `servertools.tpa.*`: Allows access to all TPA commands
  - `servertools.tpa.send`: Allows sending teleport requests (default: true)
  - `servertools.tpa.sendhere`: Allows sending teleport-here requests (default: true)
  - `servertools.tpa.accept`: Allows accepting teleport requests (default: true)
  - `servertools.tpa.deny`: Allows denying teleport requests (default: true)

## Messaging Permissions
- `servertools.message.*`: Allows access to all messaging commands
  - `servertools.message.send`: Allows sending private messages (default: true)
  - `servertools.message.reply`: Allows replying to private messages (default: true)

## Economy Permissions
- `servertools.economy.*`: Allows access to all economy commands
  - `servertools.economy.pay`: Allows paying other players (default: true)
  - `servertools.economy.balance`: Allows checking balance (default: true)
  - `servertools.economy.withdraw`: Allows withdrawing money (default: true)
  - `servertools.economy.baltop`: Allows viewing top balances (default: true)
  - `servertools.economy.addmoney`: Allows adding money to a player's balance (default: op)
  - `servertools.economy.removemoney`: Allows removing money from a player's balance (default: op)

## Player Utility Permissions
- `servertools.fly`: Allows toggling flight mode (default: op)
- `servertools.afk`: Allows use of the AFK command (default: true)

## Home Permissions
- `servertools.home.*`: Allows access to all home commands
  - `servertools.home.sethome`: Allows setting homes (default: true)
  - `servertools.home.home`: Allows teleporting to homes (default: true)
  - `servertools.home.delhome`: Allows deleting homes (default: true)
  - `servertools.home.homes`: Allows listing homes (default: true)

### Home Limit Permissions
- `servertools.home.limit.1`: Allows setting up to 1 home (default: false)
- `servertools.home.limit.5`: Allows setting up to 5 homes (default: false)
- `servertools.home.limit.unlimited`: Allows setting unlimited homes (default: false)

## Information Permissions
- `servertools.help`: Allows access to the /help command (default: true)
- `servertools.rules`: Allows access to the /rules command (default: true)

For more details on commands, see the [Commands](Commands) page.

## Notes
- Permissions with `default: true` are granted to all players by default.
- Permissions with `default: op` are only granted to server operators by default.
- Permissions ending with `.*` are group permissions that grant all child permissions.
- Home limit permissions can be used to set different home limits for different player groups.