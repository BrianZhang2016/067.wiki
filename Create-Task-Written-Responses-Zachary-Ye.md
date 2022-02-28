3a
i) The overall purpose of this program is to provide a fun and responsive game for users to enjoy. It is also meant to add to the games tab that exists on our website, which adds more things to do on our website. 
ii) The functionality of the program is essentially a simon says game. The way it operates is a randomly generated color is chosen and the user repeats that color. After the color is selected the main color disappears and the next user selected color becomes white. The game's function is to add a fun challenging game for users to enjoy. 
iii) The input of the program is the user selected color. The output of the program is a new color added if the user selects correctly. If the user loses, the program alerts the user that the game is over. 

3b
i) 
````
const panels = [
            topLeft,
            topRight,
            bottomLeft,
            bottomRight
        ];
````
ii) 
````
 const panels = [
            topLeft,
            topRight,
            bottomLeft,
            bottomRight
        ];
        return panels[parseInt(Math.random() * panels.length)];
    };
````
iii) The name of the list that is being used during the program is called “panels”. As you can see in the sequence that is offered above, the list panels contain topLeft, topRight, bottomLeft, and bottomRight. The name represents the panels that are used to represent each color. 
iv) The data within the list represents the four colors that are used by the program. The data that is contained within the list called panels represents the four colors used within the game. Of course, the names that are given represent the location of each color relative to the others. 
v) The way our program works is that there are moves that must be copied in sequence. The previous data from the previous “round” must be saved in order for this program to succeed. Without this list data, there would be no way to save the recurring rounds. You would have to play round by round individually. With the list, we are able to save the previous rounds and have them build on top of one another.  

3c
i) 
Sequencing:
 ````
  const sequence = [getRandomPanel()];
    let sequenceToGuess = [...sequence];

...

    const panelClicked = panelClicked => {
        if (!canClick) return;
        const expectedPanel = sequenceToGuess.shift();
        if (expectedPanel === panelClicked) {
````
 
Selection:
 ````
  const panelClicked = panelClicked => {
        if (!canClick) return;
        const expectedPanel = sequenceToGuess.shift();
        if (expectedPanel === panelClicked) {
            if (sequenceToGuess.length === 0) {
                //new round
                sequence.push(getRandomPanel());
                sequenceToGuess = [...sequence];
                startFlashing();
            }
        } else {
            //end game
            alert("Game Over");
        }
    };
````
 
Iteration:
````
 const sequence = [getRandomPanel()];
    let sequenceToGuess = [...sequence];

...

   sequence.push(getRandomPanel());
   sequenceToGuess = [...sequence];
   startFlashing();
````

ii) 
````
<div>
    <div onclick="panelClicked(event.currentTarget)" class="panel top-left-panel"></div>
    <div onclick="panelClicked(event.currentTarget)" class="panel top-right-panel"></div>
</div>
<div>
    <div onclick="panelClicked(event.currentTarget)" class="panel bottom-left-panel"></div>
    <div onclick="panelClicked(event.currentTarget)" class="panel bottom-right-panel"></div>
</div>
  const panelClicked = panelClicked => {
        if (!canClick) return;
        const expectedPanel = sequenceToGuess.shift();
        if (expectedPanel === panelClicked) {
````
iii) During the program sequence, the program uses a random color. This sequence checks if that random color matches up with the color the user picked. This is important to the program as it allows for the game to continue to the next round or end the game. Without this sequence the game wouldn’t be much of a game at all, as the game entirely relies on this sequence. 
iv) panelClicked is a procedure that triggers a response in which the code checks if the user selected color matches up with the color that the code randomly generated. First, a line is written in which a click of one of the four panels will lead to a response. Then a response line is written in which if the user guesses correctly, they are able to move on to the next round. If the user clicks the wrong panel, then a game over message will appear and the game will end. 

3d
i) 
First call: 
````
     const getRandomPanel = () => {
        const panels = [
            topLeft,
            topRight,
            bottomLeft,
            bottomRight
        ];
        return panels[parseInt(Math.random() * panels.length)];
    };

    const sequence = [getRandomPanel()];
    let sequenceToGuess = [...sequence];
...
    //new round
    sequence.push(getRandomPanel());
                sequenceToGuess = [...sequence];
                startFlashing();
            }
````

Second call:
````
<div>
    <div onclick="panelClicked(event.currentTarget)" class="panel top-left-panel"></div>
    <div onclick="panelClicked(event.currentTarget)" class="panel top-right-panel"></div>
</div>
<div>
    <div onclick="panelClicked(event.currentTarget)" class="panel bottom-left-panel"></div>
    <div onclick="panelClicked(event.currentTarget)" class="panel bottom-right-panel"></div>
</div>

...

 const panelClicked = panelClicked => {
        if (!canClick) return;
        const expectedPanel = sequenceToGuess.shift();
        if (expectedPanel === panelClicked) {
            if (sequenceToGuess.length === 0) {
                //new round
                sequence.push(getRandomPanel());
                sequenceToGuess = [...sequence];
                startFlashing();
            }
        } else {
            //end game
            alert("Game Over");
        }
    };
````

ii) The condition that is tested by the first call is if the sequence that is guessed matches up with the sequence that is generated. The condition that is tested by the second call is if the color that is guessed matches up with the sequence that is generated. 
iii) The result of the first call is math.random adds a random panel to the before mentioned sequence, which then the next random panel is moved to the sequence the user must guess. The result of the second call is an algorithm in which all four panels used in the program are linked. It then checks if the sequence selected by the user is the same as the sequence generated by the code. If the user is correct, another layer/round is added to the sequence. If incorrect, the user receives a game over message. 



