# Game Name: The Fire Revival Game

# Team members: 

* Sakthidevi Subramaniam – ID: 22212084
* Quincy Fernandes – ID: 22212789

# Description: 
Our game is called the 'The Revival Shooter'. It is a 2D-platformer game, in which the player, playing as an shooter, must shoot all the enemies (armies) in order to survive from them. If the enemy collides with the player, the health bar reduces. If the player loses all health bar and superpower, the player loses the game and the game ends. This game is an endless game and player can earn coins and health bar to survive in the game.

# Features
- The player can move by pressing the arrow keys, and jump by pressing the space bar.
- The player can shoot enemies with the projectile.
- The enemies will appear randomly come towards the player from the left side
- The player has a super power to boost strength.
- Coins will appear randomly on the game screen for the player to collect.
- As the game progresses, the attacking speed will increase, and game will get tough.
- The game has a health bar for the player to stay in the game and can also see their character’s health.
- If the enemy collides with the player, the health bar reduces. 
- If the player loses all health bar, the player loses the game and the game ends.
- There are fixed object such as blocks where the player can jump on.

## Outstanding Features
- Side Scrolling World
- The Player can move 360 degrees
 
# UML Diagram - Case Diagram
![use case model game](https://github.com/Qfernandes/FireRevival/assets/114498791/aea3c9ff-3488-42cf-8f60-66a678f30a03)

# Game Screenshots
## Opening Screens
![openingscreen](https://github.com/Qfernandes/FireRevival/assets/114498791/dfc7b88c-368b-4a7c-ab10-aa0963a5b045)
## Collect Coins
![collectcoins](https://github.com/Qfernandes/FireRevival/assets/114498791/38795704-bb64-4ee0-a42c-cd804aa2b153)

## Fire Projectiles at the enemies
![fireprojectiles](https://github.com/Qfernandes/FireRevival/assets/114498791/42676136-07e2-44aa-a438-a1a71ecb1fd7)

## Game over screen
### Enemies hit player, health bar lost and shows game over with time survived
![gameover](https://github.com/Qfernandes/FireRevival/assets/114498791/ed940e55-4711-4c42-8dee-be76ce3e3e13)

# BlackBox
| Test No  | Proposed Test  | Data Entered  |  Expected Result |  Actual Result |
|---|---|---|---|---|
|  1 | Move The Player Jump Player  | Arrow Key, Space Tab   | The player should move by pressing the arrow keys and jump by pressing the space bar.   |  The player can move and jump  |
|  2 | Player collects coins   |   | When the player intersects with the coins, the player can collect coins.   |  Works successfully  |
|  3 | Player on fixed object   |   | The player can stand on the block.   |  Works successfully  |
|  4 | Player shoot enemies  |  | With the weapon projectile, the player should shoot the enemy and disappear.   |  The player can shoot, and enemies disappear  |
|  5 | Enemies follow player   |  | Enemies should come towards the player.   |  Works successfully  |
|  6 | Health bar   |  | The health bar should appear above the player. The health bar reduces when the enemy hits the player.   |  Works successfully  |
|  7 | Kill player   |   | If the enemy hits the player and all health bars are lost, then the game over screen shows.   |  Works successfully  |

# Evaluation
- I should have refactored the code especially the prepare method (in my world), which had code duplication, but I wanted to do this manually, so I didn’t want the blocks and coins to be too far apart. 

- Another point about the prepare method is I used a lot of literals. To improve this, I would next time use the for loop instead of using literals, for placing the platform. 

- I should have made the player hide behind the fixed object blocks 

- Could have made a second level 

- Have superpowers spray to shoot all enemies at once. 

# Proposed Development:
* IDE: Java 
* Programming Language: Java 
* Game Engine: Greenfoot 