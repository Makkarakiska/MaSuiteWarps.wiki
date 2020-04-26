**Configuration files on BungeeCord side**

These files are used to configure MaSuiteWarps.

| File contents  | Location |
| ------------- | ------------- |
| General settings | [`plugins/MaSuite/warps/settings.yml`](https://github.com/masagameplay/MaSuiteWarps/blob/master/src/main/resources/bungee/settings.yml) |
| Messages | [`plugins/MaSuite/warps/messages.yml`](https://github.com/masagameplay/MaSuiteWarps/blob/master/src/main/resources/bungee/messages.yml) |

# Index
### `settings.yml`
* [`enable-per-warp-permission`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
### `messages.yml`
* [`warp-not-found`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp-not-found)
* [`warp-created`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp-created)
* [`warp-updated`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp-updated)
* [`warp-in-other-server`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp-in-other-server)
* [`teleported`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#teleported)
* [`no-permission`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#no-permission)
* [`warp-hover-text`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp-hover-text)
* [`warp`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-BungeeCord#warp)
***

### `enable-per-warp-permission`
This value (`true`/`false`) is used to per warp permission. If you set this to `true`, you need to give `masuitewarps.warp.to.WARPNAME` permission to the players.

###### Example
```YAML
enable-per-warp-permission: true
```

***

### `warp-created`
This message is used to inform when warp was created.
###### Example
```YAML
warp-created: "&7Created warp with name &9%warp%&7!"
```

***

### `warp-updated`
This message is used to inform when warp was updated.
###### Example
```YAML
warp-updated: "&7Updated warp with name &9%warp%&7!"
```

***

### `warp-deleted`
This message is used to inform when warp was deleted.
###### Example
```YAML
warp-updated: "&7Updated warp with name &9%warp%&7!"
```

***

### `warp-in-other-server`
This message is used to inform when warp type is `server` and the server is other than player's server.
###### Example
```YAML
warp-in-other-server: "&cWarp is in the other server!"
```

***

### `teleported`
This message is used to inform when player has been succefully teleported to the warp.
###### Example
```YAML
warp-in-other-server: "&cWarp is in the other server!"
```

***

### `no-permission`
This message is used to inform player that they don't have permission to execute specified thing.
###### Example
```YAML
no-permission: "&cNo permission"
```

***

### `warp-hover-text`
This message is used to inform player that there is click-to-teleport possibility while hovering warp's name.
###### Example
```YAML
warp-in-other-server: "&cWarp is in the other server!"
```

***

### `warp`
This section is used to build warp listing
* **`global`** -  how the global warps' title is showed in the list
* **`server`** - how the server warps' title is showed in the list
* **`hidden`** - how the hidden warps' title is showed in the list
* **`name`** -  how the warp's name is showed
* **`split`** - what character is used to split the warps
###### Example
```YAML
warp:
  global: "&7Global warps: &9"
  server: "&7Server warps: &9"
  hidden: "&7Hidden warps: &9"
  name: "&9%warp%"
  split: "&7, "
```
