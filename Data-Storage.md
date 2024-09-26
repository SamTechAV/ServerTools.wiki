# ServerTools Data Storage Guide

ServerTools uses YAML files to store persistent data for various features. This guide explains the structure and management of these storage files.

## Storage Directory Structure

The storage files are located in the `plugins/ServerTools/storage/` directory of your Minecraft server. The main storage files are:

```
ServerTools/
└── storage/
    ├── economy.yml
    └── homes.yml
```

## economy.yml

This file stores all player balance information for the economy system.

### Structure

```yaml
players:
  <uuid>:
    balance: <amount>
  <uuid>:
    balance: <amount>
  # ... (more player entries)
```

- `<uuid>`: The UUID of the player
- `<amount>`: The current balance of the player

### Example

```yaml
players:
  123e4567-e89b-12d3-a456-426614174000:
    balance: 1000.0
  987e6543-e21b-12d3-a456-426614174000:
    balance: 500.5
```

## homes.yml

This file stores all player home locations.

### Structure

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
  # ... (more player entries)
```

- `<uuid>`: The UUID of the player
- `<home_name>`: The name of the home set by the player
- `<world_name>`: The name of the world where the home is located
- `<x_coordinate>`, `<y_coordinate>`, `<z_coordinate>`: The coordinates of the home
- `<yaw>`, `<pitch>`: The rotation of the player at the home location

### Example

```yaml
players:
  123e4567-e89b-12d3-a456-426614174000:
    homes:
      home:
        world: world
        x: 100.5
        y: 64.0
        z: -200.5
        yaw: 90.0
        pitch: 0.0
      base:
        world: world_nether
        x: -50.0
        y: 40.0
        z: 75.5
        yaw: 180.0
        pitch: 30.0
```

## Data Management

1. **Automatic Management**: ServerTools automatically manages these storage files. Under normal circumstances, you shouldn't need to manually edit them.

2. **Manual Editing**: While possible, manual editing is not recommended unless absolutely necessary. If you must edit these files:
   - Stop your server
   - Make the necessary changes
   - Ensure proper YAML syntax
   - Save the file
   - Start your server

3. **Backups**: Regularly backup the entire `ServerTools/storage` directory to prevent data loss.

4. **Corruption Handling**: If a file becomes corrupted:
   - Try to restore from a backup
   - If no backup is available, you may need to delete the corrupted file and let ServerTools recreate it (note: this will result in data loss)

5. **Migration**: When moving to a new server, copy the entire `ServerTools/storage` directory to maintain player data.

6. **Permissions**: Ensure these files have the correct read/write permissions for your server process.

## Best Practices

1. **Regular Backups**: Implement a routine backup schedule for your entire server, including the ServerTools storage directory.

2. **Avoid Manual Edits**: Use in-game commands or server console commands to manage player data whenever possible.

3. **Monitoring**: Regularly check the size and integrity of your storage files, especially on large servers.

4. **Cleanup**: Consider implementing a policy for removing data of long-inactive players to manage file sizes.

5. **Version Control**: Keep track of any manual changes made to these files, preferably using a version control system.

6. **Testing**: If you need to make manual changes, test them on a separate test server before applying to your live server.

## Troubleshooting

If you encounter issues with data storage:

1. Check server logs for any error messages related to file reading or writing.
2. Verify file permissions are correct for your server environment.
3. Ensure there's adequate disk space available.
4. If a specific player is having issues, check their entry in the relevant storage file.

For persistent issues, consider reaching out to the ServerTools support channels or your server host's support team.

Remember, the stability and integrity of these storage files are crucial for maintaining player data. Always proceed with caution when dealing with these files directly.