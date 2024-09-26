# ServerTools Rules Configuration Guide

This guide explains the options available in the Rules configuration file (`rules.yml`) for ServerTools. This file allows you to customize the server rules that are displayed to players when they use the `/rules` command.

## File Location

The `rules.yml` file is located in the `plugins/ServerTools/config/` directory of your Minecraft server.

## Configuration Options

### Title

```yaml
title: "<gold><bold>Server Rules"
```

This setting determines the title displayed at the top of the rules menu. You can use MiniMessage format for styling.

### Lines Per Page

```yaml
linesPerPage: 5
```

This setting controls how many rules are displayed per page in the rules menu. Adjust this based on your server's GUI size and the length of your rules.

### Rules List

```yaml
rules:
  - "<yellow>1. <white>Be respectful to all players and staff."
  - "<yellow>2. <white>No griefing or stealing from other players."
  - "<yellow>3. <white>No spamming or excessive use of caps in chat."
  - "<yellow>4. <white>No cheating, hacking, or using mods that give unfair advantages."
  - "<yellow>5. <white>No advertising other servers or websites."
  - "<yellow>6. <white>Keep language family-friendly in public chat."
  - "<yellow>7. <white>Do not abuse glitches or exploits. Report them to staff."
  - "<yellow>8. <white>Respect others' privacy and personal information."
  - "<yellow>9. <white>Follow staff instructions and decisions."
  - "<yellow>10. <white>Have fun and enjoy your time on the server!"
```

This is where you list your server's rules. Each rule is a separate entry in the list. You can use MiniMessage format for styling individual rules.

## Advanced Customization

### Using MiniMessage Format

The rules support MiniMessage format for rich text styling. Some examples:

- `<hover:show_text:'Click for more info'>Rule with hover text</hover>` - Adds hover text to a rule
- `<click:run_command:/warp spawn>Teleport to spawn</click>` - Makes text clickable to run a command
- `<gradient:red:blue>Colorful rule</gradient>` - Creates a gradient effect

### Using PlaceholderAPI

If you have PlaceholderAPI installed, you can use placeholders in your rules. For example:

- `Current player count: %server_online%` - Displays the current number of online players
- `Server uptime: %server_uptime%` - Shows how long the server has been running

## Example Configuration

Here's an example of a fully customized `rules.yml`:

```yaml
title: "<gradient:gold:yellow><bold>MyServer Rules</gradient>"
linesPerPage: 6

rules:
  - "<yellow>1. <white>Respect all players and staff members."
  - "<yellow>2. <white>No griefing, stealing, or damaging others' property."
  - "<yellow>3. <white>Keep chat family-friendly and avoid spamming."
  - "<yellow>4. <white>No hacking, cheating, or using unfair mods."
  - "<yellow>5. <white>Do not share personal information in public chat."
  - "<yellow>6. <white>Report bugs and glitches to staff. Do not exploit them."
  - "<yellow>7. <white>No advertising other servers or websites."
  - "<yellow>8. <white>Use common sense and follow staff instructions."
  - "<hover:show_text:'Join our Discord for more info'><click:open_url:https://discord.gg/myserver><yellow>9. <aqua>Join our community Discord!</click></hover>"
  - "<yellow>10. <gradient:green:aqua>Have fun and enjoy your time on MyServer!</gradient>"
```

## Applying Changes

After modifying the `rules.yml` file:

1. Save the file.
2. Use the command `/servertools reload` in-game or from the console.
3. If the reload command doesn't work, restart your server to ensure all changes take effect.

Remember to use YAML syntax correctly, maintaining proper indentation and avoiding tab characters. It's recommended to use a YAML validator to check your configuration file for syntax errors before applying changes to your server.

## Displaying Rules to Players

Players can view the server rules by using the `/rules` command. If you want to automatically show rules to new players, you can set up a welcome message or use a plugin like DeluxeJoin to display the rules when a player first joins the server.

## Troubleshooting

If the rules aren't displaying correctly:

1. Ensure that the `rulesCommand` feature is enabled in the main `config.yml`.
2. Check that the YAML syntax in `rules.yml` is correct.
3. Verify that any placeholders you're using are properly installed and functioning.
4. Check the server console for any error messages related to ServerTools or the rules command.

If you encounter any issues, refer to the [Troubleshooting](https://github.com/SamTechAV/ServerTools/wiki/Troubleshooting) page or seek support on our [Discord server](https://discord.gg/samtech).