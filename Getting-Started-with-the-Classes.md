The heart of this mod is in the three classes, `AbstractDebugContainer`, `AbstractDebugContainerScreen`, and `IDebugTile`. (Right now, this mod's GUIs only work with respect to containers; later, I'm sure I can make all-purpose GUIs.) There are a couple necessary utility classes: `VisibilityMessage` and `StringHolder`.

1. You should start by putting the interface [IDebugTile](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/tile/IDebugTile.java) into your code somewhere; it needs no modification to work.

2. You may then copy [AbstractDebugContainer](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/inventory/AbstractDebugContainer.java) into your code, changing the import that refers to where my `IDebugTile` is (you can just use your IDE's auto-import feature for this).

3. Make sure you have a packet handler. (See [Forge docs](https://mcforge.readthedocs.io/en/1.13.x/networking/simpleimpl/) for how to do this.) Then, copy the [VisibilityMessage](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/network/VisibilityMessage.java) class to your code, and register it in your packet handler (if you don't know how to do this, just do it the same way I do it in [DebugGUIPacketHandler](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/network/DebugGUIPacketHandler.java). (Remember to change all the imports that refer to my classes.)

4. Copy [debug_gui.png](https://github.com/whizzball1/DebugGUI/blob/master/src/main/resources/assets/debuggui/textures/gui/debug_gui.png) into your resources in the appropriate place. (That's usually `assets/modid/textures/gui`.)

5. Copy [AbstractDebugContainerScreen](https://github.com/whizzball1/DebugGUI/blob/master/src/main/java/whizzball1/debuggui/inventory/AbstractDebugContainerScreen.java) into your code, changing the ResourceLocation reference to have your mod ID (so you can change the import of my mod class) and change all the other imports.

You're ready to start working with the mod! Go to "Getting the tile ready" to continue.