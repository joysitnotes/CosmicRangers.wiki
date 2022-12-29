# Cosmic Ranger
* Joyson Cardoso
* Keegan De souza
* Mohammed Matloob

## Description
Cosmic Ranger's mission is to advance across the cosmos and blast down swarms of descending alien life forms in order to block their path to Earth. The main character must shoot down advancing foes to score and win the Cosmic combat while avoiding being shot by the advancing foes and losing.

## User Requirements
1.  The player has two directions to choose from: left and right.
1. The player loses a life if they are shot by an opponent.
1. The Player's score rises if they shot an enemy, who is then destroyed.
1.  The player has a fixed number of lives, such as 20 to 50.
1.  The player wins if their score improves by between fifty and one hundred points.
1.  A feature of the Background music that the user can manually turn on by "Play Button" and off by "Pause Button"   




## Proposed Development
* IDE: Greenfoot 
* Programming Language: Java
* Game Engine: Greenfoot

## Gameplay Pages 
| Pages | Information| 
|-------|-----------------|
| Main menu Page | | 
|<img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Main_MenuV2.png" width="950" height="350"/>|fig.1 displays the primary menu page. This page would show at the beginning of each game and would have two functional buttons: "Start" and "tutorial.".|
| Tutorial Page | | 
|<img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Tutorial2.png" width="950" height="350"/>|fig.2 Shows the Tutorial page this page would appear at the start of each game as a button on the main menu page, this tutorial page would hold the basic gameplay instructions for cosmic Ranger”.|
| Main world Page | | 
|<img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Mainworld.png" width="950" height="350"/>|fig.3 Shows the main world page this page would appear when the start button has been pressed at the main menu, furthermore this page would hold two Counter display the lives counter display and the score counter display both of which would be triggered by events created by the enemy sprite(antagonist) and the hero sprite(protagonist).|
| Win Page | | 
|<img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Youwin.png" width="950" height="350"/>|fig.4 Shows the Win page this page would appear when the player has killed all the enemies and won the game, moreover this page would be holding two main functioning buttons the “Restart button” and the “Exit button”.|
| Lose Page | | 
|<img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Youlost.png" width="950" height="350"/>|fig.5 Shows the Lose page this page would appear when the player has been killed by the enemies and would result with the player losing the game, moreover this page would be holding two main functioning buttons the “Restart button” and the “Exit button”..|
<br/>

## Gameplay Sprites 
| Sprites| |Information| 
|-------|-------|-----------------|
| Enemy sprite | Enemy Bullet | | 
| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/EnemySprite.png" width="300" height="150"/>| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Enemy%20Bullet.png" width="250"/> |fig.1 Shows the enemy sprite the antagonist of this gameplay and enemy bullet which would be used to destroy the hero in battle.|
| Hero sprite | Hero Bullet | | 
| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/Hero%20Spaceship.png" width="300" height="150"/>| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/HeroBullet.png" width="250" height="150"/> |fig.2 Shows the hero sprite the protagonist of this gameplay and hero bullet which would be used to destroy the enemies in battle.|
| Play button | Pause button | | 
| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/Wiki_Images/play.png" width="300" height="150"/>| <img src="https://github.com/JoysgitHub/CosmicRangers/blob/main/images/Pause.png" width="250" height="150"/> |fig.3 This sprite demonstrate the Background Music  play and pause Buttons.|

### Black Box Tests on Game Play

| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Pressing "A"| "A" pressed | Player sprite moves to left| Player sprite moved to left | ok |
| Pressing "D"| "D" pressed | Player sprite moves to right| Player sprite moved to right | ok |
| Pressing "space"| "space" pressed | Player sprite shoots a blue bullet| Player sprite shot a blue bullet | ok |
| Pressing a all-letter keys <br/> excluding "A" and "D"| Pressing all<br/> letter keys<br/> excluding "A" and "D" | No error or effect<br/> on game play |No error or effect<br/> on game play | ok |

    

### Black Box Tests on Buttons

| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Pressing The "Start button"|"Start Button" pressed |When "Start button" is pressed the game should load and be playable. | The "Start button" when pressed loaded the game and was playable. | ok |
| Pressing The "Tutorial button"|"Tutorial Button" pressed |When "Tutorial button" is pressed the Tutorial page should load and Gameplay instruction should be available to view. | The "Tutorial button" when pressed loaded the Tutorial page and the Gameplay instruction was available to view. | ok |
| Pressing The "Back button"|"Back Button" pressed |When "Back button" is pressed the user is taken to the main menu from the tutorial page. | The "Back button" when pressed took the user back to the main menu page from the tutorial page. | ok |
| Pressing The "Exit button"|"Exit Button" pressed |When "Exit button" is pressed the user exits the game. | The "Exit button" when pressed made the user exit the game. | ok |
| Pressing The "Restart button"|"Restart Button" pressed |When "Restart button" is pressed the game should load and be playable. | The "Restart button" when pressed loaded the game and was playable. | ok |

### Black Box Tests on Counters
| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| When game starts counter loads with lives and collectable |When game starts counter loads with lives and collectable |When game starts lives counter loads by 10 and collectable counter loads by 0. |When game started the lives counter loaded as 10 and collectable counter loaded as 0.| ok |
| When "Enemy shoots bullets" hero lives deducts |When "Enemy shoots bullets" hero lives deducts |When "Enemy shoots bullets" at hero lives deducts by 1. | When "Enemy shoot bullets" at hero lives deducted by 1. | ok |
| When "Hero shoots bullets" enemy get destroyed |When "Hero shoots bullets" enemy get destroyed |When "Hero shoots bullets" at enemy the enemy gets destroyed and collectable counter should increase by 5 points. | When "Hero shoot bullets" at enemy they enemy got destroyed and collectable counter increased by 5 points. | ok |

## Evaluation
limitations or useful extensions that could be added to the application.


- One of the improvements could be adding more levels, this will extend the time the player spends playing our game.
- Add enemies with increasing level of difficulty. e.g., Boss Enemy.
- Create more obstacles to increase difficulty of the game.
- Add collectables like coins and health regenerators to extend the gameplay and make it more interesting for the player.
- A feature that could be added is, allowing the player to choose their own sprite from a range of sprites for the main character from a selection screen.
- Another feature that could be implemented is a screen that shows the player their top score or top scores of everyone.
