## @JoeA42

I developed an algorithm that builds a randomized board, between all available colors, originally the colors were truly random, but then we changed yellow boxes to be rarer, like described in the project instruction,

> 

`private void buildPath(SinglyList<SinglyList<Integer>> coordinateList, LinkedList<Box> phase, boolean yellowRoad) {`
        `SinglyNode<SinglyList<Integer>> current = coordinateList.getHead();`
        `int firstYellow = Dice.roll(3, 6);`
        `for(int i = 0; i < coordinateList.getLength(); i++){`

            `int xPos = current.getData().getHead().getData();`
            `int yPos = current.getData().getHead().getNext().getData();`

            `if(i == firstYellow | yellowRoad){`
                `phase.add((new YellowBox(xPos, yPos, 80, 80)));`
                `firstYellow += 5;`
            `}`
            `else {`
                `pickBox(xPos, yPos, phase);`
            `}`
            `current = (SinglyNode<SinglyList<Integer>>) current.getNext();`
        `}`
    `}`

***


it takes a coordinate list, of fixed coordinates defined in a separate class, this is to maintain the shape of the board, but still being able to chose a semi-random color of boxes

I also developed an algorithm that picks who is left standing in the "faulty paint ball" mini game, its a 4 player switch that uses overload, depending on how many players are playing the game.

if all but one player are knockout, that player is the winner


> 
`private void chooseWinner(boolean knockOutP1, boolean knockOutP2, boolean knockOutP3, boolean knockOutP4){`
        `if(knockOutP1&&knockOutP2&&knockOutP3&&!knockOutP4){`
            `winGame(player4);`
        `} else if(knockOutP1&&knockOutP2&&!knockOutP3&&knockOutP4){`
            `winGame(player3);`
        `} else if(knockOutP1&&!knockOutP2&&knockOutP3&&knockOutP4){`
            `winGame(player2);`
        `} else if(!knockOutP1&&knockOutP2&&knockOutP3&&knockOutP4){`
            `winGame(player1);`
        `}`
    `}`


***




`    private void chooseWinner(boolean knockOutP1, boolean knockOutP2, boolean knockOutP3){
        if(knockOutP1&&knockOutP2&&!knockOutP3){
            winGame(player3);
        } else if(knockOutP1&&!knockOutP2&&knockOutP3){
            winGame(player2);
        } else if(!knockOutP1&&knockOutP2&&knockOutP3){
            winGame(player1);
        }
    }`



***

`    private void chooseWinner(boolean knockOutP1, boolean knockOutP2){
        if(knockOutP1&&!knockOutP2){
            winGame(player2);
        } else if(!knockOutP1&&knockOutP2){
            winGame(player1);
        }
    }`