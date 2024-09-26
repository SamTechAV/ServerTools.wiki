# ServerTools Help Menu Configuration Guide

This guide explains the options available in the Help Menu configuration file (`help.yml`) for ServerTools. This file allows you to customize the help menu that is displayed to players when they use the `/help` command.

## File Location

The `help.yml` file is located in the `plugins/ServerTools/config/` directory of your Minecraft server.

## Configuration Options

### Title

```yaml
title: "<gold><bold>Server Help"
```

This setting determines the title displayed at the top of the help menu. You can use MiniMessage format for styling.

### Lines Per Page

```yaml
linesPerPage: 5
```

This setting controls how many help entries are displayed per page in the help menu. Adjust this based on your server's GUI size and the length of your help messages.

### Help Messages

```yaml
messages:
  - "<yellow>/help - Show the help menu"
  - "<yellow>/spawn - Teleport to the spawn point"
  - "<yellow>/home - Teleport to your home"
  - "<yellow>/sethome - Set your home location"
  - "<yellow>/tpa [player] - Request to teleport to a player"
  - "<yellow>/tpaccept - Accept a teleport request"
  - "<yellow>/warp [name] - Teleport to a warp point"
  - "<yellow>/msg [player] [message] - Send a private message"
  - "<yellow>/r [message] - Reply to the last private message"
  - "<yellow>/rules - View the server rules"
```

This is where you list your server's help messages. Each entry is a separate line in the list. You can use MiniMessage format for styling individual messages.

## Advanced Customization

### Using MiniMessage Format

The help messages support MiniMessage format for rich text styling. Some examples:

- `<hover:show_text:'Click to run command'><click:run_command:/spawn><yellow>/spawn - Teleport to spawn</click></hover>` - Makes the entry clickable to run the command
- `<gradient:red:blue>/command - Description</gradient>` - Creates a gradient effect

### Using PlaceholderAPI

If you have PlaceholderAPI installed, you can use placeholders in your help messages. For example:

- `<yellow>/balance - Check your balance (Current: %vault_eco_balance%)`

## Example Configuration

Here's an example of a fully customized `help.yml`:

```yaml
title: "<gradient:gold:yellow><bold>MyServer Help Guide</gradient>"
linesPerPage: 7

messages:
  - "<hover:show_text:'Click to teleport'><click:run_command:/spawn><yellow>/spawn</click> - <white>Return to the server spawn"
  - "<hover:show_text:'Click to view your balance'><click:run_command:/balance><yellow>/balance</click> - <white>Check your current balance"
  - "<yellow>/sethome [name] - <white>Set a home location"
  - "<yellow>/home [name] - <white>Teleport to a set home"
  - "<yellow>/tpa [player] - <white>Request to teleport to another player"
  - "<yellow>/msg [player] [message] - <white>Send a private message"
  - "<hover:show_text:'Click to view rules'><click:run_command:/rules><yellow>/rules</click> - <white>View the server rules"
  - "<hover:show_text:'Join our community!'><click:open_url:https://discord.gg/myserver><aqua>/discord - Join our Discord server</click></hover>"
  - "<yellow>/vote - <gradient:green:aqua>Vote for our server and get rewards!</gradient>"
```

## Applying Changes

After modifying the configuration file:

1. Save the file.
2. Use the command `/reload confirm` in-game or from the console. This is the Paper server's reload command that reloads all plugins and configurations.
3. If you experience any issues after reloading, it's recommended to restart your server to ensure all changes take effect properly.

Remember to use YAML syntax correctly, maintaining proper indentation and avoiding tab characters. It's recommended to use a YAML validator to check your configuration file for syntax errors before applying changes to your server.

Note: While the `/reload confirm` command is generally effective, a full server restart is the most reliable way to ensure all configuration changes are applied correctly, especially for more complex changes.

## Troubleshooting

If the help menu isn't displaying correctly:

1. Ensure that the `helpCommand` feature is enabled in the main `config.yml`.
2. Check that the YAML syntax in `help.yml` is correct.
3. Verify that any placeholders you're using are properly installed and functioning.
4. Check the server console for any error messages related to ServerTools or the help command.

If you encounter any issues, refer to the [Troubleshooting](https://github.com/SamTechAV/ServerTools/wiki/Troubleshooting) page or seek support on our [Discord server](https://discord.gg/samtech).