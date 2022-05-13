# Required Parts
* MEGA R3 Board ATmega 2560 [Amazon](https://www.amazon.com/dp/B01H4ZDYCE?ref=ppx_yo2ov_dt_b_product_details&th=1)
* ILI9341 3.2 inch TFT LCD Display Screen Module 3.3V Resistive Touch Panel 320x240 [Amazon](https://www.amazon.com/dp/B086ZK6VG5?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* Touch LCD Shield, 3.2 inch TFT LCD Module Mega Shield V2.2 [Amazon](https://www.amazon.com/dp/B07R4GWQN8?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* Button
* Buzzer
* Wires & Resister 
### Total Cost ~ 70$

# Hardware
![image](https://user-images.githubusercontent.com/64754419/168311854-d7cad179-e9b2-47ae-84aa-1448bd765527.png)
The TFT touch screen is able to connect directly to the arduino using an LCD shield. This shield is required for the system because the touch screen has to be 3.3V and the mega uses 5V. Reducing the power to the touch screen is not only essential for it to function, but also makes the system more viable to use for actual production. Ideally I would have liked to connect a battery to the arduino and build a box around the entire thing so that the game could be a handheld portable game. Since the shield takes up all the Vin pins from the mega, Pin 13 is set to high so that power can still be supplied to the board to power the button and other possible components to add to the game. The shield does not use up all the digital pins so extra components can be added. For future iterations I would like to add flashing LED lights and a joystick to make the game feel more like a handheld console. I could see this game becoming a viable product if futher improved appon.


***

![image](https://user-images.githubusercontent.com/64754419/168311931-fca88703-437d-42e7-af82-63c5a2b0313c.png)
The shield has holes for the pins it is not using so wires can still be connected with the shield in place. In the future I would have liked to add some 90 degree pin headers so that when the touch screen is connected to the shield the wires are not bent. The touch screen and components still work just fine, it is just a little tight getting everything to fit and the wires connected got a little messed up. For a prototype however, I beleive this will do just fine.  

***

![image](https://user-images.githubusercontent.com/64754419/168312003-e202086e-c3dd-43b9-8677-e8c994a383fc.png)
This image shows the pins the shield connects to, the shield utilizes more pins than the touch screen has. When testing sample codes for the touch sceen it was important to change the example programs since most of them were written for touch screens with a shield. Other touch screens work on 5V and is compatable with an UNO, so a shield is not always necessary depending on the touch screen you choose for your project. The ILI9341 TFT was chosen because of its larger display and pin layouts were more acurate to the libraries I was working with. This touch screen is only compatable with a mega since it uses all the 36 digital pins. 

# Code


Coding this game was the biggest part of this project and where most of my time was spent during development. There are some example programs of other games with the same libraries which became very helpful when creating my own game. The UTFT library provides functions like fillScreen and drawRect which made it easier to design the visuals of the video game.
***
![image](https://user-images.githubusercontent.com/64754419/168329281-707513ed-5c29-4ef6-9d3f-7dfd4f2c70fd.png)

Drawing objects on the screen are done by using the myGLCD object in the UTFT library. This object makes it easy to insert text and rectagles by specifying the color and pixel locations on the screen. The drawRect function takes parameters (x1,y1,x2,y2) map out the corners of the rectangle. setColor determines the color of the text and setBackColor determines the background color of the text. My drawHomeScreen method is shown below.

***
![image](https://user-images.githubusercontent.com/64754419/168337113-fb5d00c2-f317-4c21-ab60-86a0b96308e7.png)


Drawing still images is rather easy and quick to design. Filled rectangles can quickly be turned into buttons since the URTouch library can be used along side the UTFT library. URTouch determines the x and y position of the tap on the screen using myTouch.dataAvailable which sets the position of the tap into two variables which can be used by calling myTouch.getX / getY. these positions are the same as the positions used to draw rectangles to the screen. So a simple if statement to check if the x,y position is inside the parameters of the rectangle to trigger other screens to be drawn. Keeping track of the current screen is done by a global int variable where setting a page number to the variable runs other conditions in the loop. A difficult problem I frequently encountered was optimizing the loop so that only necessary conditions were being checked during different parts of the game. 

In order to get the robot to have the apperance of jumping, the object had to be repainted every loop iteration. Getting this to work smoothly took a lot of time refining parameters of the draw functions. Since the timing on the touch screen display is slightly different from the arduino, repaints were not always erasing past locations. Leaving extra white lines under the robot as it moved up and down. Rectangles the same color of the background were drawn below and above the robot each time it was redrawn to erase the previous location. It took a lot of adjustments to find the right hight of these rectangles so that the robot looks like it is jumping. This redrawing ran into other issues where it would remove parts of the top and bottom lines when jumping. 
***
![image](https://user-images.githubusercontent.com/64754419/168333207-79d448ae-c951-4a5e-aeec-b2f780d5b55a.png)
The color is intially set to white to draw the new location of the robot based on hight of the previous drawing. The color is then set to gray which is the color of the background. Rectangles are drawn above and below the robot as well as the gaps inbetween the eyes and mouth. Since the robot moves faster jumping up then it does falling down, the erase rectangle needs to be larger under the robot so that no white lines slip through from the repaint. This caused more issues since the robot would then erase part of the floor or part of the rectangle it was jumping over. I was not able to fully fix this problem since in the demo it can be seen that some of the blue rectangle gets cut off when the robot lands on it from the top. This was only a visual bug however since the x and y location of the rectangle and the robot are still saved. Also the rectangle only gets partially erased when there is contact, there were no instances I noticed when the rectangle would get cut off when the robot was not making contact. 
***
Other small additions were made for things like keeping score, determining high score and drawing the game over screen. Keeping score was pretty easy to keep track of since the object needed to be moved back to the starting position after each passthrough, so it was pretty quick to implement a counter to add one each time the object scrolled past the screen. Small reset buttons were added to each screen in case of any bugs that would cause the game to stop working. Because of this button I had to map out different spots on the screen that would do different things based on the location of the tap. Initally when the game was running, the reset button was not working since the code assumed any tap on the screen was a jump. 

If I were to continue this project, one of the first things I would do would be to further improve the graphics so that any collision does not erase things it shouldn't. An idea to make the robot jump more smoothly would be to erase the entire robot first before drawing the new location. Yet, I would assume this would cause the robot to rapidly blink as it was moving up and down. As of now, the robot has a little bit of a delay below that can be noticed when looking carefully. I decided this slight lag would be better than having the robot blinking. Since the robot stays in the same x location and the objects only move right to left. The x positions of the robot do not need to be repainted so head on collisions with the rectangles worked perfectly since only the right side of the object needed to be removed from past drawings. I would have also liked to add a second game mode where instead of jumping over objects, the robot moves left to right controlled by a joystick and the robot must avoid blue objects falling from the sky. This project has endless potential and it could be taken in any direction. 
  