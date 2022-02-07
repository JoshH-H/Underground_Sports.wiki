# The mechanics I worked on

## In-game difficulty progression

As the user engages with the mini-games, they will find that the more they progress, the harder the games become. The first sport will be the easiest and seen as an interactive tutorial, utilising only one mechanic. Giving the user an easy introduction to the game and not creating a difficulty gap that is impossible to bridge, pushing possible users away from the product. It was essential to give them an easy experience to begin with to allow the ability to master the controls as some of them would be reused in later games.

### Caber Toss

In this mini-game, the user must take a few steps forward to trigger a power-bar to appear on the user’s screen. The meter bar scales in a circle with 3 distinguishable colours to identify power and distance, throwing the caber in the green band of the bar ensures a perfect throw awarding a high score and the ability to progress forward. With this mini-game focusing primarily on the physics, it utilises one of the core game mechanics, motion and interaction between objects (Adams and Dormans, 2012); that being the physics of the player interacting with the caber, and the caber interacting with the ground.

With Caber Toss, the main mechanic was the Toss meter, which was created with simplicity in mind, allowing the user to master those controls and obtain gold. To remain as an educational product, it attempts to mimic the actual sport in Scotland, with the Scottish tosser launching the caber ahead of them. The caber forward-heavy with the tip landing first. This was mimicked in-game with the asset weighing heavier on the tip to represent that aspect of the sport. This links to the arcing of physical objects in both the real and digital world. In the Highland Games, when the caber is launched up and forward, this creates a varying trajectory for the caber. The initial toss is propelled into the air for a few seconds, then the weight of the object falls to the ground.

![image](https://user-images.githubusercontent.com/43742155/152786247-30e095ed-c9d3-4b0b-890c-9783a9e857fd.png)


### Tuna Toss

This mini-game requires the players charge up their toss. By holding the space bar, the character performs a spinning animation followed by the meter bar entering the left side of the screen. The user is required to hold the space bar down to keep the character spinning, letting go of the button will stop the animation, causing the meter bar to vanish. This mechanic requires the user to be aware of what buttons need to be held down or pressed to progress the level. If the user is holding down the space bar and presses the meter bar in the correct zone, the tuna will be launched into the air. This mimics the actual sport in Port Lincoln where the competitor must build up the strength and speed whilst remaining in control and not losing grip of the tuna.

Tuna Tossing utilises similar core mechanics to Caber Toss, in where the user must perform a perfect throw by activating the meter bar at a precise time. In this version, the ability to walk isn’t present but instead, the user must charge up their shot before tossing. This is done by holding down the space bar for a few seconds to reveal the meter bar. Another new mechanic introduced only to Tuna Toss is the seagulls. If the tuna collides with a seagull mid-air, they will snatch your fish and fly away, causing a game over.

![image](https://user-images.githubusercontent.com/43742155/152786345-6802bd36-e327-499e-adda-1abcb0b87e97.png)

![image](https://user-images.githubusercontent.com/43742155/152786389-f49c3220-1cbf-4ee5-a25c-a7259b1b7435.png)

### Hot Dog Eating

The final mini-game available to the user will be significantly harder and will utilise more complex mechanics. The user must control the 3 main functions of a hot dog eating contest: eating, drinking and burping. These features will be displayed in meter bars that will gradually increase in scale. The bars will change different colours to convey the urgency of the bar’s level. If the bar is leaning too far into the red, it will cause the user to react and reduce it as fast as they can. The user must remain in control of each bar, making sure all are kept to a minimum to avoid losing. The aim is to eat as many hot dogs as possible in a predetermined amount of time and not throw up. As this mini-game is the last one available to the user, they will have access to every level prior upon winning.

With Hot Dog Eating, as the final sport on the map, the difficulty will be raised significantly. Challenging the user to keep 3-meter bars, hunger, thirst and burping as low as possible in an allotted time, which mimics the real sport. If the player allows any of these bars to reach their maximum, they will throw up and lose (See figure 16). As you eat, your thirst bar will slowly increase, to reduce both bars the user must press and hold the specific button to play the drinking animation to avoid throwing up, resulting in a game over. Burping will be the slowest meter bar out of the others and only needs to be monitored when it reaches the red zone. If the user is unable to maintain control of all 3 bars, the character will throw up. The user will have 3 other AI opponents, each will have a different speed of eating, drinking and burping to create a sense of challenge for the player.

![image](https://user-images.githubusercontent.com/43742155/152786497-1af225e3-4906-4767-85e2-d0e5e7e0f315.png)

![image](https://user-images.githubusercontent.com/43742155/152786460-d95a452c-bb78-415f-a118-2042debb822d.png)

### Saving player progression

When the user begins Underground Sports for the first time, they can see all the locations of the sports on the world map, but they’re unable to launch them. Caber Tossing is the only sport that can be accessed first. This created the progression system for the game. This mechanic is a part of every mini-game as when each sport is won, it opened the next level. This was done using PlayerPrefs which creates a small file in the games directory that saves information regarding the game. It can be manipulated to record specific information specified by the programmer, thus saving progression, allowing the user to quit the game and return from where they left off.

![image](https://user-images.githubusercontent.com/43742155/152786121-61dc7001-a6ab-408d-ad1e-46a48d5fe458.png)