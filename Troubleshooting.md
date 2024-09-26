# ServerTools Troubleshooting Guide

This guide aims to help you resolve common issues you might encounter while using ServerTools. If you don't find a solution to your problem here, please check our [FAQ](FAQ) or reach out to our support team on [Discord](https://discord.gg/samtech).

## Table of Contents

1. [Plugin Not Loading](#plugin-not-loading)
2. [Commands Not Working](#commands-not-working)
3. [Economy Issues](#economy-issues)
4. [Home Management Problems](#home-management-problems)
5. [Teleportation Glitches](#teleportation-glitches)
6. [AFK System Malfunctions](#afk-system-malfunctions)
7. [Performance Issues](#performance-issues)
8. [Configuration Errors](#configuration-errors)
9. [Permissions Problems](#permissions-problems)
10. [Integration Issues](#integration-issues)

## Plugin Not Loading

### Symptoms
- ServerTools doesn't appear in the plugin list
- ServerTools features are not working

### Possible Causes and Solutions

1. **Incorrect Server Version**
   - Ensure your server is running a compatible version (1.16.5 or higher)
   - Update your server if necessary

2. **Missing Dependencies**
   - Check if all required dependencies (like PlaceholderAPI) are installed
   - Install any missing dependencies

3. **Corrupted Plugin File**
   - Re-download ServerTools from the official source
   - Replace the existing JAR file in your plugins folder

4. **Java Version Mismatch**
   - Verify that your server is using Java 16 or higher
   - Update Java if needed

## Commands Not Working

### Symptoms
- ServerTools commands return "Unknown command" message
- Commands don't produce the expected result

### Possible Causes and Solutions

1. **Plugin Not Loaded**
   - Refer to the "Plugin Not Loading" section above

2. **Command Disabled in Config**
   - Check `config.yml` to ensure the relevant feature is enabled
   - Enable the feature if it's disabled

3. **Permission Issues**
   - Verify that the user has the correct permissions
   - Grant necessary permissions using your permissions plugin

4. **Command Conflict**
   - Check for command conflicts with other plugins
   - Use the full command (e.g., `/servertools:command`) to bypass conflicts

## Economy Issues

### Symptoms
- Balances not updating correctly
- Economy commands not functioning

### Possible Causes and Solutions

1. **Vault Not Installed or Outdated**
   - Ensure Vault is installed and up to date
   - Restart the server after installing or updating Vault

2. **Economy Storage Corruption**
   - Check `storage/economy.yml` for any obvious errors
   - Restore from a backup if available, or manually correct errors

3. **Economy Feature Disabled**
   - Verify that the economy feature is enabled in `config.yml`

## Home Management Problems

### Symptoms
- Unable to set or teleport to homes
- Homes disappearing or incorrect locations

### Possible Causes and Solutions

1. **Storage File Corruption**
   - Examine `storage/homes.yml` for any obvious errors
   - Restore from a backup or manually correct errors

2. **World Not Loaded**
   - Ensure all worlds referenced in home locations are loaded
   - Remove or update homes in non-existent worlds

3. **Home Limit Reached**
   - Check if the player has reached their home limit
   - Adjust home limits in the configuration if necessary

## Teleportation Glitches

### Symptoms
- Teleportation requests not sending or receiving
- Players teleporting to incorrect locations

### Possible Causes and Solutions

1. **Teleportation Feature Disabled**
   - Verify that teleportation is enabled in `config.yml`

2. **Permission Issues**
   - Check that players have the correct teleportation permissions

3. **World Guard or Similar Plugin Interference**
   - Ensure ServerTools has priority in protected regions
   - Configure WorldGuard to allow ServerTools teleportation

## AFK System Malfunctions

### Symptoms
- AFK status not triggering or updating correctly
- AFK messages not displaying

### Possible Causes and Solutions

1. **AFK Feature Disabled**
   - Check if the AFK feature is enabled in `config.yml`

2. **Incorrect AFK Timer Setting**
   - Verify the `auto-afk-time` setting in `config.yml`
   - Adjust the timer if it's set too high or low

3. **Plugin Conflict**
   - Disable other AFK plugins that might interfere
   - Ensure ServerTools has priority for AFK management

## Performance Issues

### Symptoms
- Server lag when using ServerTools features
- High CPU or memory usage

### Possible Causes and Solutions

1. **Outdated Plugin Version**
   - Update ServerTools to the latest version

2. **Excessive Data in Storage Files**
   - Clean up old or unnecessary data from storage files
   - Implement a data cleanup policy

3. **Resource-Intensive Settings**
   - Review and adjust settings that might cause high resource usage
   - Increase intervals for recurring tasks in the config

## Configuration Errors

### Symptoms
- Plugin features not working as expected
- Console errors related to configuration

### Possible Causes and Solutions

1. **YAML Syntax Errors**
   - Use a YAML validator to check your config files
   - Correct any syntax errors found

2. **Incorrect Configuration Values**
   - Review the configuration guide to ensure all values are valid
   - Reset to default config and reconfigure if necessary

3. **Outdated Configuration File**
   - Compare your config with the latest default config
   - Update any missing or outdated sections

## Permissions Problems

### Symptoms
- Players unable to use commands they should have access to
- Permissions not applying correctly

### Possible Causes and Solutions

1. **Incorrect Permission Nodes**
   - Verify that the correct permission nodes are being used
   - Reference the permissions documentation for correct nodes

2. **Permission Plugin Conflict**
   - Ensure your permissions plugin is compatible with ServerTools
   - Check for any conflicting permission setups

3. **Group Inheritance Issues**
   - Review group hierarchies in your permissions plugin
   - Ensure permissions are inherited correctly

## Integration Issues

### Symptoms
- Features relying on other plugins (e.g., PlaceholderAPI) not working
- Integration-dependent commands failing

### Possible Causes and Solutions

1. **Missing or Outdated Dependencies**
   - Verify all required plugins are installed and up to date
   - Check console for any dependency-related errors on startup

2. **Plugin Load Order**
   - Ensure ServerTools loads after its dependencies
   - Adjust load order in your server startup script if necessary

3. **Incompatible Plugin Versions**
   - Check compatibility between ServerTools and integrated plugins
   - Update plugins to compatible versions

If you've tried these solutions and are still experiencing issues, please gather the following information and reach out to our support team:

- ServerTools version
- Server type and version
- Relevant sections of your server log
- Any error messages you're seeing
- Steps to reproduce the issue

Our support team will be happy to assist you further in resolving any persistent issues.