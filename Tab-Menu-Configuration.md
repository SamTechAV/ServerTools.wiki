# ServerTools Tab Menu Configuration Guide

This guide explains the options available in the Tab Menu configuration file (`tabmenu.yml`) for ServerTools.

## File Location

The `tabmenu.yml` file is located in the `plugins/ServerTools/config/` directory of your Minecraft server.

## Prerequisites

- Ensure that LuckPerms is installed and properly configured on your server.
- The `tabMenu` feature must be enabled in the main `config.yml` file.

## Configuration Options

### Refresh Interval

```yaml
# Refresh interval in ticks (20 ticks = 1 second)
refresh-interval: 40
```

This setting determines how often the tab menu updates. Lower values will update more frequently but may impact performance.

### Header Frames

```yaml
# Header frames for animation
header-frames:
  - "<gradient:blue:light_purple>Welcome to the Server!</gradient>"
  - "<rainbow>Enjoy your stay!</rainbow>"
  - "<gold>Don't forget to vote!</gold>"
  - "<green>Join our Discord!</green>"
```

These are the messages that will be displayed at the top of the tab menu. The plugin will cycle through these frames, creating an animated effect. You can add or remove frames as needed.

### Footer Frames

```yaml
# Footer frames for animation
footer-frames:
  - "<gray>Players online: <green>%server_online%</green>"
  - "<gray>Your ping: <green>%player_ping%</green>"
  - "<gray>Website: <aqua>www.example.com</aqua>"
  - "<gray>Store: <yellow>store.example.com</yellow>"
```

Similar to header frames, these messages will be displayed at the bottom of the tab menu. You can use PlaceholderAPI placeholders here for dynamic content.

### Name Format

```yaml
# Name format in the tab list
name-format: "<group_color><group_name> <white>| "
```

This setting determines how player names are formatted in the tab list. The `<group_color>` and `<group_name>` placeholders will be replaced with the appropriate values from LuckPerms.

### Group Colors

```yaml
# Group colors for tab names
group-colors:
  default: "<gray>"
  vip: "<green>"
  mod: "<blue>"
  admin: "<red>"
```

Here you can define custom colors for different player groups. The group names should match those in your LuckPerms configuration.

## Advanced Customization

### Using MiniMessage Format

The tab menu supports MiniMessage format for rich text styling. Some examples:

- `<gradient:red:blue>Colorful Text</gradient>` - Creates a gradient effect
- `<rainbow>Rainbow Text</rainbow>` - Creates a rainbow color effect
- `<hover:show_text:'Hover text here'>Hover Me</hover>` - Adds hover text

### Using PlaceholderAPI

You can use any PlaceholderAPI placeholder in your header and footer frames. For example:

- `%player_name%` - Displays the player's name
- `%server_tps%` - Displays the server's TPS
- `%vault_eco_balance%` - Displays the player's balance (if Vault is installed)

## Example Configuration

Here's an example of a fully customized `tabmenu.yml`:

```yaml
refresh-interval: 60

header-frames:
  - "<gradient:red:gold>Welcome to MyServer!</gradient>"
  - "<rainbow>Epic Survival Experience</rainbow>"
  - "<aqua>Vote for us at vote.myserver.com</aqua>"

footer-frames:
  - "<gray>Players: <green>%server_online%/%server_max_players%</green> | TPS: <yellow>%server_tps%</yellow>"
  - "<gray>Your Balance: <gold>$%vault_eco_balance%</gold> | Ping: <green>%player_ping%ms</green>"
  - "<yellow>Join our Discord: discord.gg/myserver"

name-format: "<group_color>[<group_name>] "

group-colors:
  default: "<gray>"
  donor: "<green>"
  vip: "<light_purple>"
  mvp: "<aqua>"
  staff: "<red>"
```

## Applying Changes

After modifying the `tabmenu.yml` file:

1. Save the file.
2. Use the command `/servertools reload` in-game or from the console.
3. If the reload command doesn't work, restart your server to ensure all changes take effect.

Remember to use YAML syntax correctly, maintaining proper indentation and avoiding tab characters. It's recommended to use a YAML validator to check your configuration file for syntax errors before applying changes to your server.

## Troubleshooting

If the tab menu isn't displaying correctly:

1. Ensure LuckPerms is installed and configured correctly.
2. Check that the `tabMenu` feature is enabled in the main `config.yml`.
3. Verify that all players have a group assigned in LuckPerms.
4. Check the server console for any error messages related to ServerTools or the tab menu.

If you encounter any issues, refer to the [Troubleshooting](https://github.com/SamTechAV/ServerTools/wiki/Troubleshooting) page or seek support on our [Discord server](https://discord.gg/samtech).