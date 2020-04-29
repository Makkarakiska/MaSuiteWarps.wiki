This is a list of commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/warp <warp> [player] [-s]` 
**Permissions:** 
* `masuitewarps.warp` - permission to use this command
* `masuitewarps.cooldown.override` - permission to override cooldown
* `masuitewarps.warmup.override` - permission to override warmup
* `masuitewarps.warp.server` - permission to warp to global warps
* `masuitewarps.warp.global` - permission to warp to server warps
* `masuitewarps.warp.hidden` - permission to warp to hidden warps
* `masuitewarps.warp.to.WARP_NAME` - if per warp permissions are enabled, this will grant permission to teleport specified warp. (Replace `WARP_NAME` with the name of your warp). Use `*` to give allow overriding per warp permission.
* `masuitewarps.warp.silent` - permission to warp players without the warping message
 
**Arguments:**
* `warp` name of the warp
* `player` optional parameter to warp other players. 
    * **Requires** ``masuitewarps.warp.other`` permission
* `-s` warp player silently

**Description:** Warp to specified target. If player is given, it will warp the player to the warp.

***

##### `/setwarp <warp> <hidden|public> <server|global>`
**Permission:** `masuitewarps.warp.set`  
**Arguments:**
* `warp` name of the warp
* `hidden/public` is warp hidden or public?
    * Hidden `masuitewarps.warp.set.hidden`
    * Public `masuitewarps.warp.set.public` 
* `server/global` is warp server or global warp?
    * Global `masuitewarps.warp.set.global`
    * Server `masuitewarps.warp.set.server`  
   
**Description:** Creates or updates specified warp point with given parameters. By default, warp is public and global.

***

##### `/delwarp <warp>`
**Permission:** `masuitewarps.warp.delete`
**Arguments:**
* `warp` name of the warp

**Description:** Deletes specified warp point. **Please note this is a permanent removal!**

***

##### `/warps`
**Permission:** `masuitewarps.warp.list`

**Description:** Lists all warps from cache

***