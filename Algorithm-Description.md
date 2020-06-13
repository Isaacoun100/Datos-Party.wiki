## Board Randomizer

An algorithm that builds a randomized board, using all available box colors was developed and implemented while creating the board. Originally, the colors of the boxes were truly random, but then we decided that yellow boxes will appear less than others, as described in the project's instruction,

> 

![image](https://user-images.githubusercontent.com/36778393/84343435-6a331280-ab65-11ea-8550-a27f15260c95.png)


It takes a list of fixed coordinates defined in a separate class. This is made to maintain the shape of the board, while still being able to choose a semi-random color of boxes.

***

## Running the Game

The game searches on a list which has the player’s order of their respective turns (located on the Round class) the player that is currently playing and stores it on a node located on the Turn class. Then, the Player on this node gets a random number from 1 to 12 from a roll method in the Dice class and starts moving through the board, changing it’s position frequently and checking if there’s a star on each Box it stands on. Finally, when it runs out of movement, it activates the action on the box it stands on. The action depends on the color of the box, which varies from:
* BlueBox: has no effect on player
* GreenBox: adds 3 coins to the player
* RedBox: takes 3 coins from the player
* YellowBox: activates a special event

## YellowBox’s action
When the Game starts, it creates a stack and fills it with a mix of properly-quantized events (made with enums). The events are stored on a normal singly list in order and, to be added randomly on the stack, the method called reset events will choose a number randomly between 0 and the length of the list minus 1 and uses this number as index to get a random node from the list. This node is then removed from the list and added to the stack. The process is repeated until the list is empty.
When a player steps on one of this boxes, the stack pops out one of the following events:
Duel: Activates a minigame 1v1 against a random player. The winner gains 10 coins while 10 coins are reduced from the loser. The event is added 10 times on the stack.
Steal coins: The player who activates this event is given the chance to steal a random sum of coins to a player of its choice. The event appears 10 times on the stack.
Gift coins: A random cum of coins will be subtracted from the player that lands on the box, and also these coins will be distributed between all the players playing currently. Appears only once on stack.
Lose star: Player who activates this event will lose a star which will be given to a random player. Appears once.
Win 2 stars: Player gets 2 stars, which will increase its chance of winning. Appears 3 times on stack.
Win 5 stars: Player gets 5 stars, increasing its chance of winning even more. Appears once.
Steal star: Player takes a star from a random player. Appears 3 times.
Teletransport: Takes player to a random box on map. Appears 10 times.
Swap players: The player swaps positions with a random player. Appears 5 times.
When landing on one of these boxes, the box will pop an enum from the stack and put it on a switch case that will choose a method accordingly.

## Player order
Once the number of rounds, number of players and their names are selected, they all will appear on a list in the order that the user gives the input of their names, but in the game they will probably appear in a different order. This is because the list of players in the board is different from the one that displays on the board, this because all players list in order in the first list, but once this list finishes to get all the input from the list, it gives them a random number from 1 to 6 as in a dice, when a number is assigned to a player then another player cannot be assigned with the same number, this way we avoid duplicity and the chance of a second round of sorting.
The user will input any combination of characters as long as the name doesn’t exceed the 8 characters limit, if this happens, the program will ask the user to input their name again. If the user presses OK without typing any character or pressed “X” or Cancel, they will be given the generic name of “Player” plus the number of player that the user is.
Once all players have a unique number then the players will be sorted according to that number to generate a random sorting of the players. Once in the board the players sprite will correspond to the order that the players input their name.


***

## Faulty paintball algorithm

Another important algorithm picks who is left standing in the "faulty paint ball" mini game. It's a 4 player switch that uses overload, depending on how many players are playing the game.

if all players are knocked out except one, that player is the winner


> 

![image](https://user-images.githubusercontent.com/36778393/84342200-32769b80-ab62-11ea-809a-fb1f9ee6866a.png)

***

