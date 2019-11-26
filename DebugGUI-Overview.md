DebugGUI is a library that modders can extend to produce functional, temporary GUIs for their mods, in order to test their blocks without having to spend time making interfaces that work. It provides several useful functionalities, such as:
* Unlimited (max 65536) slots represented by one slot, through which you can scroll with buttons
* Unlimited (I do not know the max) buttons (or widgets) represented by one widget, through which you can scroll with buttons
* A text display system made for easy editing of displayed values, with automatic pagification (and an efficient algorithm that I'm proud of)

It is full of useful functions to make production easy and fast, so that very little actually depends on your work.

Right now, this cannot be downloaded from Maven as a dependency for your dev workspaces. (This is because I have no idea how to do this, and my current methods are super not working, so if you think you can help or if you have a great method to easily publish to mavens, please let me know! I would greatly appreciate it.) For now, you have to copy about five classes into your code, so I'll explain how to do that in the "Getting Started" page.