Once I had a general idea for my game I made a new unity project and began whiteboxing the level, testing out certain mechanics and how they synergized with my player character controller. 
![image](https://user-images.githubusercontent.com/72388492/117315410-94797700-ae7f-11eb-8a95-52fdc82b5c3e.png)
In this initial design, some of the platforms were too narrow, making it extremely difficult to turn in place on them, without falling off.
I subsequently made the narrower platforms wider to make the game a bit more fair to the player.



![image](https://user-images.githubusercontent.com/72388492/117315538-b3780900-ae7f-11eb-803a-6b4a3af2e77b.png)

In the game's whitebox I created some new scripts that disabled some of the platform's mesh renderers when the player came into contact with them. This made the platforms invisible, but still solid to the player. I also coded some platforms that disabled the players mesh renderer making them invisible while in contact with the platform.

I also wanted to implement some kind of interactable and created some script for a key that unlocks a door. 