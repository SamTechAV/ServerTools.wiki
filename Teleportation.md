# ServerTools Teleportation

ServerTools includes a teleportation system that allows players to request teleports to other players and manage these requests.

## Features

- Send teleport requests to other players
- Accept or deny incoming teleport requests
- Request other players to teleport to you

## Configuration

Teleportation settings can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  teleportCommands: true

tpa:
  tpaAcceptSymbol: " ✔ "
  tpaAcceptSymbolColor: "GREEN"
  tpaAcceptHoverText: "<green>Click to accept"
  tpaDenySymbol: " ✘ "
  tpaDenySymbolColor: "RED"
  tpaDenyHoverText: "<red>Click to deny"
  tpaAccepted: "<green>Your teleport request was accepted. Teleporting to %target%."
  tpaRequestAccepted: "<green>You accepted %requester%'s teleport request."
  tpahereAccepted: "<green>Your teleport request was accepted. %target% is teleporting to you."
  tpahereRequestAccepted: "<green>You accepted %requester%'s request to teleport to them."
  tpRequestDenied: "<red>Your teleport request was denied."
  tpDenyConfirmation: "<red>You denied the teleport request."
```

## Commands

- `/tpa <player>` - Send a teleport request to another player
- `/tpahere <player>` - Request another player to teleport to you
- `/tpaccept` - Accept an incoming teleport request
- `/tpdeny` - Deny an incoming teleport request

## Permissions

- `servertools.tpa.send` - Allows sending teleport requests
- `servertools.tpa.sendhere` - Allows sending teleport-here requests
- `servertools.tpa.accept` - Allows accepting teleport requests
- `servertools.tpa.deny` - Allows denying teleport requests

## Usage

1. To teleport to another player:
   - Use `/tpa <player>` to send a request
   - The target player will receive a message with options to accept or deny
   - If accepted, you will be teleported to their location

2. To request a player to teleport to you:
   - Use `/tpahere <player>` to send a request
   - The target player will receive a message with options to accept or deny
   - If accepted, they will be teleported to your location

3. When receiving a teleport request:
   - Use `/tpaccept` to accept the request
   - Use `/tpdeny` to deny the request
   - You can also click on the accept/deny symbols in the chat message if enabled

## Notes

- Teleport requests expire after a certain time (configurable by server admins)
- Players can only have one outgoing teleport request at a time
- The teleportation system respects protected areas and other plugins' restrictions

For any issues or further customization, please refer to the main configuration file or contact your server administrator.