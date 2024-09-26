# ServerTools Home Management

The Home Management system in ServerTools allows players to set, teleport to, and manage multiple home locations.

## Features

- Set multiple homes
- Teleport to homes
- Delete homes
- List all set homes
- Configurable home limits

## Configuration

Home Management can be configured in the main `config.yml` file. Here are the relevant settings:

```yaml
features:
  homeManager: true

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

## Commands

- `/sethome [name]` - Set a home at your current location
- `/home [name]` - Teleport to a set home
- `/delhome [name]` - Delete a set home
- `/homes` - List all your set homes

## Storage

Home data is automatically stored and managed by the plugin in the `storage/homes.yml` file. While it's possible to manually edit this file, it's generally recommended to use in-game commands for home management.

### Manual Configuration (Advanced)

If you need to manually adjust home data, you can edit the `storage/homes.yml` file. The structure is as follows:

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

Example:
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
```

**Important:** Always make a backup before manually editing storage files. Incorrect edits can lead to data loss or corruption.

## Permissions

- `servertools.home.sethome` - Allows setting homes
- `servertools.home.home` - Allows teleporting to homes
- `servertools.home.delhome` - Allows deleting homes
- `servertools.home.homes` - Allows listing homes
- `servertools.home.limit.<number>` - Sets the maximum number of homes a player can have