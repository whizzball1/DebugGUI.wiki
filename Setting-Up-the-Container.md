`AbstractDebugContainer` has most everything you need already in it. It's time to extend it into a non-abstract ` `T extends AbstractDebugContainer` class.

1. `visibleSlotInit()` fills a `HashMap` called `debugSlots` with all the `Slot`s formed by your tile's `ItemHandler`. (If you have more than one of those, you should override this in your `T` to fill `debugSlots` accordingly. Make sure that when you do this, your `debugSlots` map is not missing any IDs; that is, you should make sure each new slot you have has the next int ID.) 

2. `otherInventoriesInit()` should generally be overridden in case you have another inventory visible (such as the player's inventory). If you're displaying the player's inventory, you should make sure that your `T` class has the player inventory when it is created (this is naturally passed into `createMenu` in your tile entity) and hten you can just copy the implementation from my example, `DebugContainer`.

3. You should make sure to call the `init()` function from within your `T` constructor at such a time as you are ready, because it will then run the two `init` functions already listed. In my `DebugContainer`, I run it after I set `PlayerInventory`, because I need that for `otherInventoriesInit()`.

4. If you're going to have another inventory than the one in the GUI (such as the player's inventory) you should implement `transferStackInSlot()`. You can review any Minecraft inventory to see how this is done, or if you're just adding the player's inventory, you can use my implementation from `DebugContainer`.

5. Now, as usual, make sure to register your Container in `onContainerRegistry`. If you don't know how to do this, it is helpful to observe a tutorial such as McJty's or look at my implementation in `DebugGUI`.

You may now go to "Setting up your Screen".