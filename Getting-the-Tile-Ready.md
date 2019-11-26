A tile entity which is capable of housing an `AbstractDebugContainer` needs to implement `IDebugTile` in order to receive `VisibilityMessage`s. So, find your tile and implement `IDebugTile` by implementing the two methods given. You can see [TestTile](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/tile/TestTile.java#L35) lines 35 to 41 to see this in action.

Observe that, for safety, we check if the tile entity actually has that number of slots in its `ItemHandler`. (Modify this accordingly if you have more than one ItemHandler, of course.)

Prepare to implement the method `createMenu` (also in `TestTile`) so that once you have your container, you can open it.

Move to "Setting Up the Container".