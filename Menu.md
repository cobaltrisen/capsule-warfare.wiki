![Menu](http://i.imgur.com/kEWULGP.png)
# Menu
The game's menu is the only thing currently implemented, and it is possibly the most important thing.
The menu is comprised of different "frames" which are navigated by use of buttons.
In the background, there is a video of an older version of the game as a placeholder, and some music made by me, which is also very much a placeholder.
## Animations
Each frame has an animator on it, allowing it to be animated. The menu system uses this to create smooth transitions between frames. When you click a button, your current frame moves to the left and the destination frame comes out from the left. During a transition, buttons are disabled to combat button spam, which sometimes breaks the menu.
## Adding a frame
To add a frame, copy one of the existing ones. Modify it as you like (make sure you rename it too.) Once you have created the frame, you can connect it to another frame by setting a button to fire the MenuManager.GoToFrame method, with the frame name as an argument. Finally, go to the MenuManager object and add an entry for your frame into the Frames array.