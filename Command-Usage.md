This is a list of commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/warp <warp> [player]` 
**Permissions:** 
* `masuitewarps.warp` - permission to warp 
* `masuitewarps.cooldown.override` - permission to override cooldown
 
**Arguments:**
* `warp` name of the warp
* `player` optional parameter to warp other players. 
    * **Requires** ``masuitewarps.warp.other`` permission

**Description:** Warp to specified target. If player is given, it will warp the player to the warp.

***

##### `/setwarp <warp> [<hidden|global>]`
**Permission:** masuitewarps.warp.set  
**Arguments:**
* `warp` name of the warp
* `hidden/global` optional parameter to set warp hidden or server warp
    * Hidden `masuitewarps.warp.set.hidden`
    * Server `masuitewarps.warp.set.server`
    * Global `masuitewarps.warp.set.global` 
   
**Description:** Creates or updates specified warp point with given parameters. By default, warp is public and global.

***

##### `/delwarp <warp>`
**Permission:** masuitewarps.warp.delete
**Arguments:**
* `warp` name of the warp

**Description:** Deletes specified warp point. **Please note this is a permanent removal!**

***

##### `/warps`
**Permission:** masuitewarps.warp.list  
**Description:** Lists all warps from cache

***