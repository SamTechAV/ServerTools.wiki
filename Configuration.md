# ServerTools Complete Configuration Guide

This guide provides a comprehensive overview of all configuration options for ServerTools. It covers the main configuration file, storage files, and additional configuration files.

## Table of Contents
1. [Directory Structure](#directory-structure)
2. [Main Configuration (config.yml)](#main-configuration-configyml)
3. [Storage Files](#storage-files)
4. [Additional Configuration Files](#additional-configuration-files)
5. [Usage Notes](#usage-notes)

## Directory Structure

```
ServerTools/
├── config.yml
├── config/
│   ├── tabmenu.yml
│   ├── rules.yml
│   ├── help.yml
│   └── LegacyCombat.yml
└── storage/
    ├── economy.yml
    └── homes.yml
```

## Main Configuration (config.yml)

The main configuration file for ServerTools.

### General Features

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
  legacyCombat: false  # 1.8 combat
```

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

### Game Mode Messages

```yaml
gamemode:
  gmcMessage: "<green>You are now in Creative mode."
  gmsMessage: "<green>You are now in Survival mode."
  gmspMessage: "<green>You are now in Spectator mode."
  gmaMessage: "<green>You are now in Adventure mode."
```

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

### Direct Messaging

```yaml
directmessaging:
  msgUsage: "<red>Usage: /msg <player> <message>"
  replyUsage: "<red>Usage: /r <message>"
  noOneToReplyTo: "<red>You have no one to reply to."
  msgFormatSender: "[<red>me</red> <gray>-></gray> <red>%recipient%</red>] %message%"
  msgFormatRecipient: "[<red>%sender%</red> <gray>-></gray> <red>me</red>] %message%"
```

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

### Fly Command

```yaml
fly:
  playerOnly: "<red>This command can only be used by players!"
  noPermission: "<red>You don't have permission to use this command."
  enabled: "<green>Flight mode enabled."
  disabled: "<red>Flight mode disabled."
```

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

## Storage Files

#These Files are automatically generated and configured by the plugin
### economy.yml

Stores player balance information:

```yaml
players:
  <uuid>:
    balance: <amount>
```

### homes.yml

Stores player home locations:

```yaml
players:
  <uuid>:
    homes:
      <home_name>:
        world: <world_name>
        x: <x_coordinate>
        y: <y_coordinate>
        z: <z_coordinate>
        yaw: <yaw>
        pitch: <pitch>
```

## Additional Configuration Files

### tabmenu.yml

Configures the tab menu display:

```yaml
refresh-interval: 40
header-frames:
  - "<gradient:blue:light_purple>Welcome to the Server!</gradient>"
  - "<rainbow>Enjoy your stay!</rainbow>"
  - "<gold>Don't forget to vote!</gold>"
  - "<green>Join our Discord!</green>"
footer-frames:
  - "<gray>Players online: <green>%server_online%</green>"
  - "<gray>Your ping: <green>%player_ping%</green>"
  - "<gray>Website: <aqua>www.example.com</aqua>"
  - "<gray>Store: <yellow>store.example.com</yellow>"
name-format: "<group_color><group_name> <white>| "
group-colors:
  default: "<gray>"
  vip: "<green>"
  mod: "<blue>"
  admin: "<red>"
```

### rules.yml

Defines server rules:

```yaml
title: "<gold><bold>Server Rules"
linesPerPage: 5
rules:
  - "<yellow>1. <white>Be respectful to all players and staff."
  - "<yellow>2. <white>No griefing or stealing from other players."
  # ... (additional rules)
```

### help.yml

Configures the help menu:

```yaml
title: "<gold><bold>Server Help"
linesPerPage: 5
messages:
  - "<yellow>/help - Show the help menu"
  - "<yellow>/spawn - Teleport to the spawn point"
  # ... (additional help messages)
```

### LegacyCombat.yml

Configures the legacy combat system:

```yaml
weapon_damage:
  WOODEN_SWORD: 4
  GOLDEN_SWORD: 4
  # ... (additional weapon damages)
disable_sweep_attacks: true
critical_hit_multiplier: 1.5
```

## Usage Notes

1. After modifying any configuration file, restart your server or reload the plugin for changes to take effect.
2. Use MiniMessage syntax for formatting text in these configuration files.
3. Ensure that the YAML syntax is correct to avoid loading errors.
4. Regularly backup your configuration and storage files.
5. Test significant changes on a development server before applying them to a live environment.
6. Some features may require additional permissions or plugin dependencies to function correctly.

For more detailed information on specific features or commands, please refer to the respective sections of our wiki or the plugin documentation.