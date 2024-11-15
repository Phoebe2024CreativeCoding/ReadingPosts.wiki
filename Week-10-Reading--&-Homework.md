Custom Switch: 

I decided to create a custom switch through paper folding. When the paper folds, the LED lights up.

[Video](https://drive.google.com/file/d/1oth7e8cfPgT7OQgQEnotE-a8MKgoQQGz/view?usp=sharing) of the documentation. 

Concept and Plan:

Idea 1: Inspired by the doodle jump game. I want to create a simple game where the player jumps, moves left and right. I plan to use the three buttons on the physical computing sensors to move the player. 

Simple version: [Simple game](https://editor.p5js.org/Phoebe-PangNYU/full/Ze_cGxxuF)

Pseudo Code: 

Initialize the variables:
Define x,y,size of the player
Define the jump, jump speed and gravity of the game
Make an array that contains the rectangles of the platform game

Function setup (){
Create canvas
Define the x,y, of the player
}

Function Draw(){
Set background color
Draw the platform function
Draw the player function
Draw the money function
Draw the ellipses of the buttons(will use three different buttons to control it)
If (player is jumping){
let player jump at jumpspeed and then let jump speed slow down based on the gravity
}
if(not jumping){
Let gravity is true;
}
}
Draw platform collision
Platform(){
Draw array of platforms 
}
platform collision(){
For each platform, check if the player’s bottom edge is on top of the platform (indicating a potential collision).
if(players bottom edge is at or below the platform top and players horizontal position within the platform boundaries){
Collision is detected
}
if(collision is detected){
Set the y-position to the platform top 
Stop jump and reset the jump speed
}

}
Money(){
Draw the money 
}
Player(){
Draw the player
Constrain(player within canvas)
}
mousePressed(){
If (mouseX clicks within the parameters of the left ellipse){
Player’s x position moves left
}
if(mouseX clicks within the parameters of the center ellipse){
Player’s Y position moves up
}
if(mouseX clicks within the parameters of the right ellipse){
Player’s x position moves right 
}
}

Idea 2: Spinner Wheel 

Simple Code [here](https://editor.p5js.org/Phoebe-PangNYU/full/wgHehvxtH)

Pseudo Code:

Spinner wheel 
Initialize Variables
Set angle to 0 (initial angle of spinner).
Set speed to 0 (initial speed of spinning).
Set is spinning to false (initially not spinning).
Setup (){
Create a canvas.
}
Draw (){
Set background color
Move origin to center
Draw large circle
Split the circle into eight sections 
Draw arrow in the center of the circle
Draw the small circle in the center 
If(spinning is true){
The arrow will move and reduce speed
if(spinning is less than the minimum number){
Stop spinning
}
}
}
Draw each section(){
Fill color of each corresponding section
Draw the arcs
}
mousepressed(){
If mouse is pressed(){
spinner==true;
}
}

****
Reading Reflection:

In the introduction of his book, Hartz explores DIY practices that blend art and design, drawing from his rural Canadian background to highlight the impact of DIY culture—especially DIY electronic art—on society, culture, and politics. He outlines what each chapter will cover and what this book will be about. In my opinion, a critical concept that he explains is the importance of fostering a “DIY mindset.” Hartz encourages artists and creators to engage with the world through hands-on, self-directed experimentation and problem-solving skills. This involves working directly with technology and materials, often outside conventional norms, and embracing the “imperfections” that arise in the artistic process. He suggests that DIY culture can be a form of “protest and critique.” 

I believe this is important because sometimes, as artists, we get so caught up with the end result and its perfection that we forget about the experimentation that comes along with it. Sometimes, we forget that the most creative projects come from creative ways that artists use to repurpose and modify; innovation doesn’t have to come from the most high-tech resources or the most perfect technologies. The DIY mindset/culture allows individuals to shape their own practices and meanings in a deeply personal way. 