# ServerTools Legacy Combat Configuration Guide

This guide explains the options available in the Legacy Combat configuration file (`LegacyCombat.yml`) for ServerTools. This file allows you to customize the 1.8-style combat mechanics for your server.

## File Location

The `LegacyCombat.yml` file is located in the `plugins/ServerTools/config/` directory of your Minecraft server.

## Configuration Options

### Weapon Damage

```yaml
weapon_damage:
  WOODEN_SWORD: 4
  GOLDEN_SWORD: 4
  STONE_SWORD: 5
  IRON_SWORD: 6
  DIAMOND_SWORD: 7
  NETHERITE_SWORD: 8
  WOODEN_AXE: 3
  GOLDEN_AXE: 3
  STONE_AXE: 4
  IRON_AXE: 5
  DIAMOND_AXE: 6
  NETHERITE_AXE: 7
  DEFAULT: 1  # Default damage for fists or other items
```

This section allows you to set the base damage values for different weapons. Adjust these values to balance combat according to your server's preferences.

### Disable Sweep Attacks

```yaml
disable_sweep_attacks: true
```

Set this to `true` to disable sweep attacks (the area-of-effect attack introduced in 1.9+), or `false` to keep them enabled.

### Critical Hit Multiplier

```yaml
critical_hit_multiplier: 1.5
```

This setting determines the damage multiplier for critical hits. A value of 1.5 means critical hits will do 50% more damage than normal hits.

## Advanced Customization

You can add more weapon types or custom items to the `weapon_damage` section if needed. For example:

```yaml
weapon_damage:
  # ... existing weapons ...
  TRIDENT: 8
  CUSTOM_ITEM: 10
```

## Example Configuration

Here's an example of a fully customized `LegacyCombat.yml`:

```yaml
weapon_damage:
  WOODEN_SWORD: 4
  GOLDEN_SWORD: 4
  STONE_SWORD: 5
  IRON_SWORD: 6
  DIAMOND_SWORD: 7
  NETHERITE_SWORD: 8
  WOODEN_AXE: 3
  GOLDEN_AXE: 3
  STONE_AXE: 4
  IRON_AXE: 5
  DIAMOND_AXE: 6
  NETHERITE_AXE: 7
  TRIDENT: 8
  BOW: 2
  CROSSBOW: 3
  DEFAULT: 1

disable_sweep_attacks: true
critical_hit_multiplier: 1.75
```

## Applying Changes

After modifying the `LegacyCombat.yml` file:

1. Save the file.
2. Use the command `/servertools reload` in-game or from the console.
3. If the reload command doesn't work, restart your server to ensure all changes take effect.

Remember to use YAML syntax correctly, maintaining proper indentation and avoiding tab characters. It's recommended to use a YAML validator to check your configuration file for syntax errors before applying changes to your server.

## Compatibility Notes

- The legacy combat system is designed to emulate 1.8-style PvP mechanics. It may not be fully compatible with all plugins or game modes.
- Some aspects of combat, such as attack speed, are handled differently in modern Minecraft versions and may not be fully adjustable through this configuration.
- Consider testing these settings thoroughly on a separate world or server before applying them to your main server.

## Troubleshooting

If the legacy combat mechanics aren't working as expected:

1. Ensure that the `legacyCombat` feature is enabled in the main `config.yml`.
2. Check that the YAML syntax in `LegacyCombat.yml` is correct.
3. Verify that there are no conflicting combat or PvP plugins active on your server.
4. Test the settings with different weapon types to ensure they're being applied correctly.
5. Check the server console for any error messages related to ServerTools or combat mechanics.

If you encounter any issues, refer to the [Troubleshooting](https://github.com/SamTechAV/ServerTools/wiki/Troubleshooting) page or seek support on our [Discord server](https://discord.gg/samtech).