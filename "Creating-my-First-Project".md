# My First Project
> _this project is also [located in here](https://github.com/rdadrl/came5/blob/master/examples/moving_ball.html)_  

In general, the CaME5 consists of a few main functions with many having a callback. Your sketch has to have a **setup** and **draw** functions in order to have and start the animation of the canvas. Optionally, if you would like to update the state of an element, use the **update** function. We don't recommend using **draw** function to update elements' states because the update function runs on every tick rather than sticking to the **draw** functions FPS limit.  
  
## Creating the canvas element
In your setup function, create a canvas element by referencing **createCanvas** class, and optionally, assigning it to a variable.

    var canvas;
    
    function setup() {
        canvas = createCanvas();
    }

Once you refresh the page, you will see a canvas 800x600 canvas element with no id has been created. If you want to create the canvas with a custom resolution and with an id, simply add these parameters into the function:  

    canvas = new createCanvas(800, 600, "myId");  

The default values for them is 800px width, 600px height and id as null.  
## Updating the canvas
We created the canvas but we haven't specified any draw function, yet. CaME5 doesn't start the loop cycle until a draw function is present. So, let's add it by:  

    function draw() {
        //draw function
    }  

Now the loop cycle has started but still, we are not drawing anything on the screen. Let's create a red circle! (So all our code should look like this)  
    var canvas,
        myCircle;
    
    function setup() {
        canvas = new createCanvas();
        myCircle = circle(100,100,20); //position x, position y, and radius
    }
    
    function draw() {
        fill("red"); //Fill the circle with red
    }
You should now see a red ball floating in the left corner of the screen!
![Red Ball Picture](https://i.imgur.com/gOziDuX.png)
Brilliant!

## Update Function
If we wanted to add some animation to our project, we would need to update states of the objects we created. Simply create an update function below our setup function like this:  

    function update() {
        //update function
    }
Let's make our ball drop endlessly! We will simply change our balls y value on the coordinate system. Let's make our update function:  

    function update() {
        myCircle.y += 5;
    }
You should be able to see our red ball falling, and even falling out of the screen! Let's stop it by checking whether it's out of our sight. 
 
    function update() {
       myCircle.y += 5;
            
       if (myCircle.y > 800) {
           myCirlce.y = 0;
       }
    }
![Ball Droping](https://media.giphy.com/media/3oipY35Q1xYItYRD06/giphy.gif)

## Adding onclick Event
What if we wanted to create an onclick event onto myCircle? Simple! In our setup function, add an onclick event to it by:  

    myCircle.onclick = function () {
        // On click function
    }
  
We may move the circle 50 pixels to the right whenever the user hits it! So let's just add this:  

    myCircle.onclick = function () {
        myCircle.x += 50;
    }
  
Fantastic job!  
![Ball Game](https://media.giphy.com/media/4ZgHnhtqFORhLLj8Cj/giphy.gif)