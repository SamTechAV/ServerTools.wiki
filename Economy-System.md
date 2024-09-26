# ServerTools Economy System

The Economy System in ServerTools provides a comprehensive set of features for managing in-game currency on your server.

## Features

- Balance checking and management
- Player-to-player transactions
- Bank notes for physical currency representation
- Admin commands for adding or removing money
- Top balance leaderboard

## Configuration

The Economy System can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  economy: true
  bankNotes: true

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
```

## Commands

- `/balance [player]` - Check your balance or another player's balance
- `/pay <player> <amount>` - Send money to another player
- `/withdraw <amount>` - Withdraw money as a bank note
- `/baltop` - View the top 10 richest players
- `/addmoney <player> <amount>` - (Admin) Add money to a player's balance
- `/removemoney <player> <amount>` - (Admin) Remove money from a player's balance

## Storage

Player balances are automatically stored and managed by the plugin in the `storage/economy.yml` file. While it's possible to manually edit this file, it's generally recommended to use in-game commands for balance management.

### Manual Configuration (Advanced)

If you need to manually adjust balances, you can edit the `storage/economy.yml` file. The structure is as follows:

```yaml
players:
  <uuid>:
    balance: <amount>
```

Example:
```yaml
players:
  123e4567-e89b-12d3-a456-426614174000:
    balance: 1000.0
```

**Important:** Always make a backup before manually editing storage files. Incorrect edits can lead to data loss or corruption.

## Vault Integration

ServerTools' Economy System is designed to work with Vault. This allows compatibility with other plugins that use Vault for economy functions.

To use the economy features, ensure you have Vault installed and properly configured on your server.