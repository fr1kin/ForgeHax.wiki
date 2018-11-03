Player > **AutoBucket** automatically places water beneath your player to avoid fall damage.

AutoBucket will automatically move a water bucket from your inventory to hotbar and use it. Beware: as of now, hitting a corner of a block will still kill you because the check [isn't 100% correct](https://github.com/fr1kin/ForgeHax/blob/master/src/main/java/com/matt/forgehax/mods/AutoBucketFallMod.java#L22).

`.autobucket enabled <0/1>`

`.autobucket preHeight <10.0>` - how far below to check before preparing

`.autobucket height <15.0>` - minimum fall distance to activate



[Video Showcase](https://youtu.be/5L76Z80yrlI)