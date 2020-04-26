**Configuration files on Spigot side**

These files are used to configure MaSuiteWarps.

| File contents  | Location |
| ------------- | ------------- |
| Configuration | [`plugins/MaSuite/warps/config.yml`](https://github.com/masagameplay/MaSuiteWarps/blob/master/src/main/resources/bukkit/config.yml) |

# Index
### `config.yml`
* [`cooldown`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-Spigot#cooldown)
* [`warmup`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-Spigot#warmup)
* [`warp-sign`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-Spigot#warp-sign)
***

### `cooldown`
This variable is used to set cooldown length. Set this to `0` if you don't want to have cooldown.

###### Example
```YAML
cooldown: 3
```

***

### `warmup`
This variable is used to set warmup length. Set this to `0` if you don't want to have warmup.

###### Example
```YAML
warmup: 3
```

***

### `warp-sign`
This section is used to build warp sign.
* **`first`** - the first line of the warp sign
* **`second`** - the secondline of the warp sign
* **`third`** - the thirdline of the warp sign
* **`fourth`** - the fourth line of the warp sign

###### Example
```YAML
warp-sign:
  first: "" # First line
  second: "&9Teleportation" # Second line
  third: "&r%warp%" # Third line
  fourth: "" # Fourth line"
```

