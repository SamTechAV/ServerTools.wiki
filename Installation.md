# ServerTools Installation Guide

This guide provides detailed steps for installing and setting up ServerTools on your Minecraft server.

## Prerequisites

- A Minecraft server running Spigot or Paper (version 1.16.5 or higher)
- Server operator status or file access to your server
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed on your server

## Optional Dependencies

- [Vault](https://www.spigotmc.org/resources/vault.34315/) (required for economy features)
- [LuckPerms](https://luckperms.net/) (required for custom tab menu)

## Installation Steps

1. Download the latest version of ServerTools from [Spigot](https://www.spigotmc.org/resources/servertools.XXXXX/)
2. Stop your Minecraft server if it's running
3. Navigate to your server's `plugins` folder
4. Copy the downloaded ServerTools.jar file into the `plugins` folder
5. Start your Minecraft server

## Post-Installation Setup

1. Once the server has started, a new folder named `ServerTools` will be created in the `plugins` directory
2. Stop the server
3. Navigate to `plugins/ServerTools`
4. Open `config.yml` in a text editor
5. Review and adjust the settings according to your preferences
6. Save the changes to `config.yml`
7. Start the server again

## Verifying Installation

1. Join your Minecraft server
2. Run the command `/servertools version` or `/st version`
3. If installed correctly, you should see the current version of ServerTools

## Configuring Permissions

1. If using a permissions plugin, grant the necessary permissions to players and groups
2. Refer to our [Permissions](https://github.com/SamTechAV/ServerTools/wiki/Permissions) page for a full list of available permissions

## Enabling Optional Features

- To enable economy features, install Vault and an economy plugin of your choice
- To enable the custom tab menu, install LuckPerms

## Troubleshooting

If you encounter any issues during installation:

1. Check the server console for error messages
2. Verify that you're using a compatible server version
3. Ensure all required dependencies are installed
4. Check our [FAQ](https://github.com/SamTechAV/ServerTools/wiki/FAQ) or [Troubleshooting](https://github.com/SamTechAV/ServerTools/wiki/Troubleshooting) pages

For additional help, join our [Discord server](https://discord.gg/samtech) or open an issue on our [GitHub repository](https://github.com/SamTechAV/ServerTools/issues).