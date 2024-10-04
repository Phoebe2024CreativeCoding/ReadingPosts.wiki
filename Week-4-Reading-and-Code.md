**TEHCHING HSIEH’s clock:**

I find it interesting that Hsieh does not call his clock artwork a piece of object but “life.” Looking at the subject of his clock, I understand why he chose to interpret his art this way, as the action of clocking in represents going to work, and to many people, work is an integral part of their lives. I also really respect his dedication to his craft, as consistently clocking in every hour for a year is incredibly hard to do. 

<img width="436" alt="Screenshot 2024-10-02 at 9 11 36 PM" src="https://github.com/user-attachments/assets/16cda560-ff4c-4762-ae83-ed959e9b6b76">


**Sweeper Clock by Maarten Bas:**

Again, similar to Hsieh’s clock, I was fascinated by the amount of effort put into creating a “clock.” Sweeping debris/garbage is such an ordinary action; everyone has swept debris/garbage at least once in their lifetime, but it also represents the repetitive nature of such a hollow endeavor. I was also interested in why Bas chose debris rather than any other medium, such as metal, glass, or natural materials, but I could not find any documentation on this. 

**John Durham Peters, Marvelous Clouds. Chapter: The Times and the Seasons Reflection**

I find John Durham Peters's Marvelous Clouds, Chapter: The Times and the Seasons, a really comprehensive read as it tells the history of clocks from ancient till modern times. The sheer amount of examples that Peters has on various clocks and time communication tools across different cultures and religions is astounding, and it demonstrates the fascination humans have with the concept of time and our desire to record it. I particularly like Neur Thompson’s comment on how, before modern timekeeping, many people used “task orientation” to measure time. Looking back at my own experiences, I have always looked at my phone or other digital devices to tell the time; if possible, in the future, I would like to experience reading a less "mechanical" clock such as a sandglass or even a sundial.   

**Time exercise 1: Create a sketch where something changes every second (eg a shape changes color, position etc)**

[Time Exercise 1](https://editor.p5js.org/Phoebe-PangNYU/full/ZKRwUUPQk)

********Time exercise 2: Mini calendar ********

[Time Exercise 2](https://editor.p5js.org/Phoebe-PangNYU/full/tPQKYZk0S)

**Ideate and brainstorm 3 different ways of tracking time: **

**Brainstorm 1:**

Idea 1 was inspired by Carl Linnaeus, who tracked the 24-hour day through plants. I chose a flower called the moonflower(Ipomoea alba). It's a flower that only starts blooming in the late afternoon and closes around sunrise. A person would need to measure the exact time the flower starts blowing and the increment of the bloom as each hour passes by. As the flower closes, they would need to write down the exact time it closes to get an accurate representation of how time flows through this flower. 

**Brainstorm 2:**

I wanted to track the movement of the moon. To split the moon's rotation into hours, I found out that it rotates 13.2 degrees daily, meaning it rotates 0.55 degrees per hour. A person will draw a dot with each 0.55 degree, and there should be a total of 24 dots lined up on a page every day. As each day starts, the person will indent the line to draw the dots every time. 

**Brainstorm 3:**

I wanted to track time through the number of minutes it takes to finish a bottle of soda. I'll measure the time it takes for a person to finish a large bottle of drink, and as each bottle is finished, a drawing of the bottle is added onto a screen. By the end of the day, the screen shows the hypothetical amount of drinks a person would have consumed within 24 hours. 


**Create 3 design sketches accommodated by pseudocode:**

**First Design: **
This program will change a white rectangle to a green ellipse every 4 seconds.

Setup the code(){
 Create a canvas that is 400 by 400.
 Make the coordinates of the rectangle in the center. 
}
Draw the code(){
 Set the background as black. 
 Declare the time “seconds” as a variable.
 If (seconds is divisible by 4){
   Fill the shape underneath as green.
   Create an ellipse at the center of the canvas.
}Else{
   Fill the shape underneath as white.
   Create a rectangle at the center of the canvas.
}
Print the current seconds on the screen. 
}
[Pseudocode 1](https://editor.p5js.org/Phoebe-PangNYU/full/jxGoKEi6K)

**Second Design:**
This program will make a circle move every five seconds and when the circle is at the edge of the canvas it will move back 

Declare the variables x-coordinate,y-coordinate and the ball’s speed.
If the ball is not moving, declare it as false.
Setup the code(){
  Create a canvas that is WindowWidth by WindowHeight.
  Let x equal 0;
  Let y equal the center of the canvas’ height. 
}
Draw the code(){
 Set the background as gray. 
 Declare the time “seconds” as a variable.
 Create a circle with the variable x and y. 
  If (seconds is divisible by 5){
    Ball will move.
}Else{
    Ball will not move.
}
  If(define ballmove){
    The ball will move with a speed of 20 each framerate
}
  if(ball hits the edge of canvas){
    The ball will move in the reverse direction 
 }
}
[Pseudocode 2](https://editor.p5js.org/Phoebe-PangNYU/full/5D1qSgtaU)

**Third Design: **
This program will make an arc every minute/second/hour, and when the minutes can be divided by 2, the colors of each arc will reverse. It is a rendition of XinXin’s clock arc. 

Declare colorReverse as false.
Setup the code(){
 Create a canvas that is 600 by 600.
 Let the angles be calculated in degrees.

}
Draw the code(){
 Set the background as white. 
 Declare the time seconds, minutes, and hours.
 Create a circle with the variable x and y. 
 Move the coordinates so that the translation is in the center of the canvas.
 Rotate the arcs clockwise.
 If (minutes is divisible by 2){
   colorReverse is false.
}Else{
   colorReverse is true.

}
If( colorReverse defined){
   There is no stroke
   Fill light yellow
   Create small circle
   Fill dark pink
   Create an arc that increases per second
   Fill dark orange 
   Create arc that increases per minute
   Fill light orange/yellow 
   Create arc that increase per hour
}else{
   There is no stroke
   Fill dark pink/orange
   Create small circle
   Fill light yellow
   Create an arc that increases per second
   Fill orange 
   Create arc that increases per minute
   Fill dark orange
   Create arc that increase per hour
 }
}
[Pseudocode 3](https://editor.p5js.org/Phoebe-PangNYU/full/8eJQk78wU)





