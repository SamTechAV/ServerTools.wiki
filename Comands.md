# ServerTools Commands

This page lists all available commands for ServerTools, organized by category.

## Game Mode Commands
| Command | Description | Permission |
|---------|-------------|------------|
| `/gmc` | Change game mode to Creative | `servertools.gamemode.creative` |
| `/gms` | Change game mode to Survival | `servertools.gamemode.survival` |
| `/gmsp` | Change game mode to Spectator | `servertools.gamemode.spectator` |
| `/gma` | Change game mode to Adventure | `servertools.gamemode.adventure` |

## Teleportation Commands
| Command | Description | Permission |
|---------|-------------|------------|
| `/tpa` | Send a teleport request to a player | `servertools.tpa.send` |
| `/tpahere` | Request a player to teleport to you | `servertools.tpa.sendhere` |
| `/tpaccept` | Accept a teleport request | `servertools.tpa.accept` |
| `/tpdeny` | Deny a teleport request | `servertools.tpa.deny` |

## Messaging Commands
| Command | Description | Usage | Aliases | Permission |
|---------|-------------|-------|---------|------------|
| `/msg` | Send a private message to a player | `/msg <player> <message>` | `/tell`, `/w` | `servertools.message.send` |
| `/r` | Reply to the last received private message | `/r <message>` | - | `servertools.message.reply` |

## Economy Commands
| Command | Description | Usage | Aliases | Permission |
|---------|-------------|-------|---------|------------|
| `/pay` | Pay another player | `/pay <player> <amount>` | - | `servertools.economy.pay` |
| `/balance` | Check your balance | `/balance` | `/bal` | `servertools.economy.balance` |
| `/withdraw` | Withdraw money from your account | `/withdraw <amount>` | - | `servertools.economy.withdraw` |
| `/baltop` | Shows top 10 player balances | `/baltop` | - | `servertools.economy.baltop` |
| `/addmoney` | Adds money to a player's balance | `/addmoney <player> <amount>` | - | `servertools.economy.addmoney` |
| `/removemoney` | Removes money from a player's balance | `/removemoney <player> <amount>` | - | `servertools.economy.removemoney` |

## Player Utility Commands
| Command | Description | Usage | Aliases | Permission |
|---------|-------------|-------|---------|------------|
| `/fly` | Toggle flight mode | `/fly` | `/togglefly` | `servertools.fly` |
| `/afk` | Toggle AFK status | `/afk` | - | `servertools.afk` |

## Home Commands
| Command | Description | Usage | Aliases | Permission |
|---------|-------------|-------|---------|------------|
| `/sethome` | Set a home location | `/sethome [homeName]` | - | `servertools.home.sethome` |
| `/home` | Teleport to a home | `/home [homeName]` | - | `servertools.home.home` |
| `/delhome` | Delete a home | `/delhome [homeName]` | - | `servertools.home.delhome` |
| `/homes` | List your homes | `/homes` | `/listhomes` | `servertools.home.homes` |

## Information Commands
| Command | Description | Usage | Permission |
|---------|-------------|-------|------------|
| `/help` | Shows the help menu | `/help [page]` | `servertools.help` |
| `/rules` | View the server rules | `/rules [page]` | `servertools.rules` |

For more details on permissions, see the [Permissions](Permissions) page.