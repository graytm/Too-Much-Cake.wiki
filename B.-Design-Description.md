Our Too Much Cake game is split into several Verilog files that are responsible for different functions throughout the game. We used our Too Much Cake file as our top file and called the other Verilog files into our Too Much Cake. This set up made the setup for each function and debugging simpler and faster. We added comments throughout each module so that we could more easily jump back into our program and others could understand what each section is doing. 

## **_Too_Much_Cake.v_**
Too_Much_Cake is the top function for the game. The function of this Verilog file is bring together all of the different functions from the other files so that they can work together seamlessly. Aside from bringing together all of the other files, Too Much Cake also creates the colors that are used within the game and the border surrounding the game's screen. To create all the game colors, we only used the colors red (R), green (G), and blue (B). To get other colors besides those three, we combined them together. The color combinations were as follows: (R + B = Purple, B + G = Cyan, G + R = Yellow, all colors = white, and no colors = Black). Using this, we were able to put all our colors for each block in the game into our Too Much Cake v-file.

## **_clk_convert.v_**
The function of this file is to update the speed of both Guy and the cakes moving on the screen. It also converts the FPGA clock which is 50mH to the 20mH from the game's VGA so that the signal can be read in properly. The update collect is used to make sure that the objects in the game(Guy, Cake, Trucks, and apple) have the same collect speed as the VGA board. 

## **_Guy.v_**
The Guy verilog file sets the parameters for Guy's speed, direction, and size. To create the size of guy, the Guy file takes inputs from the xLength and yLength variables from the VGA controller file. The xLength and yLength are then used as a reference to add to, in order to make sure Guy is the correct size (ie our code says + 10'd15, meaning Guys length is 15 in that direction). Guy's speed is determined from a finite state machine, and his direction is taken from outputs given from button controls on the FPGA board. The speed is similar to the size in that it is in reference to the x and yLength, however, when guy moves 10'd3 per clk tick, he is not increasing size, rather he is "shifting" in the direction pressed at that rate.

## **_Apple.v_ and Truck.v**
Our files Apple and Truck were created to designate the position and size of our trucks and apples on the screen. To determine the size of the apples and trucks inputs from xLength and yLengths were used. There are 5 apples and 15 trucks used throughout the game. There are 6 cakes in the 11 of the trucks, 3 trucks have 7 cakes, and one truck has 8 cakes. The trucks are correlated with the positions where the cakes comes out of. 
The 5 apples contain numbers corresponding to their positions and the order that they should be collected. They take outputs from the collision file to determine if they have been hit.  

## **_text.v_**
The text verilog controls all the text used in the game. It uses the inputs from xLength and yLength to create the numbers inside of the apples, the Easy and Hard text displayed at the top left screen for each level, the display of Nice when the player wins or Too Much Cake when the player loses. The numbers and letters where made in Pixel style block font and the scale from Cameron Burgess's words were used to create the correct sizing. 

## **_Easy.v and Hard.v_**
Our files Easy and Hard were created to be two different difficulty levels that the player can choose from when playing. Easy and Hard both create the amount of cakes that are used for their level and take inputs from xLength and yLength to create the size of the cakes. For both Easy and Hard, we assigned the cakes to specific "trucks", which is the x position of the cake, that the cakes are shot from. We then randomly picked the y position of the cakes to create the spacing between the cakes. The main difference between the Easy level and the Hard level is the amount of cakes coming from each truck and the amount of trucks that have cake coming from them. In the Easy level, all the physical trucks are still seen, however the cake that come out of some of the trucks is turned to 1'b0, meaning that nothing will come out. This gap in cakes makes this level much easier to complete by the player.

## **_collision.v_**
The function of the collision file is to determine the next state that the game should go to, the logic the game should follow if an apple or cake is hit, and determine if the player has won or lost. A finite state machine was used to determine how the game should change states and if else statements were used to determine what should happen next if an apple was hit. The if else statements take in outputs from the apple.v, easy.v, hard.v, and the border from the Too Much Cake file. For this collision file, 7 states were used. These states were alive1, alive2, alive3, alive4, alive5, win, and gameover. The player begins the game in the alive1 state and is told to get apple 1. If they do this, then it moves up to alive2 where it will tell them to get apple 2. If the player is continuously successful, then this will continue to alive5, where if they get the last apple, the player will receive the win state. However, if at any point the player hits a cake or border, then he will receive the gameover state and will need to restart.

## **_Lab_4_1.v_**
This file was taken from the hexadecimal lab 4 that we created in class. The purpose of this file is to take the output of next state from the collision file and display a number that corresponds with the next state. For example, if the current state is for Guy to go to apple 1 and Guy retrieves apple 1 the hexadecimal screen will change from the number 1 to the number 2 to correspond with the second apple on the game screen. 

## **_VGA_Controller.v_**
The last file called out in the Too Much Cake game is the VGA controller. This file creates 4 porches, two which are horizontal and the other two are vertical. This file is responsible for creating and sending out outputs so that the VGA can run. The file contains the logic for xLength and yLength which are created as counters that go through the pixel to create what will be on the screen, it sets the area of pixels displayed, and sets the horizontal and vertical sync signals. Our module was borrowed from Cameron Burgess's frogger game. We slightly changed some of the variables name of his VGA file, but the core functions stayed the same. 





  