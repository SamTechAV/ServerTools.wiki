# ServerTools Main Configuration Guide

This guide explains the options available in the main configuration file (`config.yml`) for ServerTools.

## File Location

The `config.yml` file is located in the `plugins/ServerTools/` directory of your Minecraft server.

## Configuration Options

### Feature Toggles

```yaml
features:
  economy: true
  bankNotes: true
  tabMenu: true
  homeManager: true
  joinLeaveMessages: true
  gameModeCommands: true
  teleportCommands: true
  messagingCommands: true
  flyCommand: true
  helpCommand: true
  rulesCommand: true
  afk: true
  legacyCombat: false
```

- `economy`: Enable/disable the economy system (requires Vault)
- `bankNotes`: Enable/disable bank note functionality
- `tabMenu`: Enable/disable custom tab menu (requires LuckPerms)
- `homeManager`: Enable/disable home management system
- `joinLeaveMessages`: Enable/disable custom join/leave messages
- `gameModeCommands`: Enable/disable game mode shortcut commands
- `teleportCommands`: Enable/disable teleportation commands
- `messagingCommands`: Enable/disable private messaging system
- `flyCommand`: Enable/disable the fly command
- `helpCommand`: Enable/disable the custom help command
- `rulesCommand`: Enable/disable the custom rules command
- `afk`: Enable/disable the AFK system
- `legacyCombat`: Enable/disable 1.8-style combat mechanics

### Join and Leave Messages

```yaml
joinandleave:
  joinMessage: |
    [<green>+</green>]%player_name% Joined.
    [<blue>Discord</blue>] Your discord
    or more if you want

  quitMessage: |
    [<red>-</red>]%player_name% Left.
```

Customize the messages displayed when players join or leave the server. You can use MiniMessage formatting and PlaceholderAPI placeholders.

### Game Mode Messages

```yaml
gamemode:
  gmcMessage: "<green>You are now in Creative mode."
  gmsMessage: "<green>You are now in Survival mode."
  gmspMessage: "<green>You are now in Spectator mode."
  gmaMessage: "<green>You are now in Adventure mode."
```

Set custom messages for game mode changes.

### Teleport Request (TPA) Settings

```yaml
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

Customize TPA request appearances and messages.

### Direct Messaging

```yaml
directmessaging:
  msgUsage: "<red>Usage: /msg <player> <message>"
  replyUsage: "<red>Usage: /r <message>"
  noOneToReplyTo: "<red>You have no one to reply to."
  msgFormatSender: "[<red>me</red> <gray>-></gray> <red>%recipient%</red>] %message%"
  msgFormatRecipient: "[<red>%sender%</red> <gray>-></gray> <red>me</red>] %message%"
```

Configure private messaging formats and usage messages.

### Economy Settings

```yaml
economy:
  playerOnly: "<red>This command can only be used by players!"
  noPermission: "<red>You don't have permission to use this command."
  playerNotFound: "<red>Player not found or not online."
  invalidAmount: "<red>Invalid amount. Please enter a positive number."
  insufficientFunds: "<red>Insufficient funds."
  balanceUsage: "<red>Usage: /balance [player]"
  balanceMessage: "<green>%player%'s balance: $%balance%"
  payUsage: "<red>Usage: /pay <player> <amount>"
  paymentSent: "<green>You sent $%amount% to %player%."
  paymentReceived: "<green>You received $%amount% from %player%."
  balTopHeader: "<gold>===== Top 10 Balances ====="
  balTopEntry: "<yellow>%position%</yellow>. %player%: <green>$%balance%"
  addMoneyUsage: "<red>Usage: /addmoney <player> <amount>"
  moneyAdded: "<green>Added $%amount% to %player%'s balance."
  moneyReceived: "<green>$%amount% has been added to your balance."
  removeMoneyUsage: "<red>Usage: /removemoney <player> <amount>"
  moneyRemoved: "<green>Removed $%amount% from %player%'s balance."
  moneyDeducted: "<green>$%amount% has been deducted from your balance."
  withdrawUsage: "<red>Usage: /withdraw <amount>"
  withdrawSuccess: "<green>You withdrew %amount%. New balance: %balance%"
  banknote:
    name: "<gold>%currency% Bank Note"
    description: "<white>Right-click to deposit %amount% into your account."
    lore:
      - "<yellow>Amount: %amount%"
      - "<gray>Right-click to deposit"
    currency: "Dollar"
    depositSuccess: "<green>Successfully deposited %amount% into your account."
    depositFailed: "<red>Failed to deposit the bank note. Please try again."
```

Customize economy-related messages and bank note appearance.

### Fly Command

```yaml
fly:
  playerOnly: "<red>This command can only be used by players!"
  noPermission: "<red>You don't have permission to use this command."
  enabled: "<green>Flight mode enabled."
  disabled: "<red>Flight mode disabled."
```

Set messages for the fly command.

### Home Management

```yaml
home:
  maxHomes: 3
  homeLimits:
    servertools.home.limit.1: 1
    servertools.home.limit.5: 5
    servertools.home.limit.unlimited: -1  # Use -1 for unlimited homes
  playerOnly: "<red>This command can only be used by players!"
  noPermission: "<red>You don't have permission to use this command."
  setHome: "<green>Home '%home_name%' set!"
  teleportHome: "<green>Teleported to home '%home_name%'."
  noHomeSet: "<red>You have not set a home named '%home_name%' yet."
  homeDeleted: "<green>Your home '%home_name%' has been deleted."
  noHomeToDelete: "<red>You don't have a home named '%home_name%' to delete."
  homeLimitReached: "<red>You have reached the maximum number of homes."
  listHomes: "<green>Your homes: %homes%"
  noHomesSet: "<red>You have not set any homes yet."
```

Configure home limits and related messages.

### AFK Module

```yaml
afk:
  auto-afk: true
  auto-afk-time: 300 # Time in seconds before a player is set to AFK automatically
  messages:
    afk-enabled: "<yellow>You are now AFK."
    afk-disabled: "<yellow>You are no longer AFK."
    player-afk: "<yellow>%player_name% is now AFK."
    player-returned: "<yellow>%player_name% is no longer AFK."
```

Configure AFK settings and messages.

## Applying Changes

After modifying the `config.yml` file:

1. Save the file.
2. Use the command `/servertools reload` in-game or from the console.
3. If the reload command doesn't work, restart your server to ensure all changes take effect.

Remember to use YAML syntax correctly, maintaining proper indentation and avoiding tab characters. It's recommended to use a YAML validator to check your configuration file for syntax errors before applying changes to your server.