Our Too Much Cake game is split into several Verilog files that are responsible for different functions throughout the game. We used our Too Much Cake file as our top file and called the other Verilog files into our Too Much Cake. This set up made the setup for each function and debugging simpler and faster. We added comments throughout each module so that we could more easily jump back into our program and others could understand what each section is doing. 

**_Too_Much_Cake.v_**
***
Too_Much_Cake is the top function for the game. The function of this Verilog file is bring together all of the different functions from the other files so that they can all work together seamlessly. Other than bringing together all of the other files, Too Much Cake also creates the colors that are used within the game and the border surrounding the game's screen. 

**collision.v**
***
The function of the collision file is to determine the next state that the game should go to, the logic the game should follow if an apple or cake is hit, and determine if the player has won or lost. A finite state machine was used to determine how the game should change states and if else statements were used to determine what should happen next if an apple was hit. The if else statements take in outputs from the apple.v, easy.v, hard.v, and the border from the Too Much Cake file.
  