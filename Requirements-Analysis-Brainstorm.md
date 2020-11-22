*Rephrase using the following terminology:*

1. *“Shall” is used only when application of a procedure is mandatory.*
2. *“Should” is used only when application of a procedure is recommended.* 
3. *“May” and “need not” are used only when application of a procedure is optional.*
4. *“Will” indicates futurity and never indicates any degree of requirement for application of a procedure.*

## MVP High Level Requirements:

1. The robot shall be able to hold a writing utensil. 

    1.1) The robot shall be able to keep hold of the the writing utensil while drawing on the drawing surface. 

    1.2) The robot may use hand attachment(s) to maintain hold on the writing utensil if it is not able to do so on its own. 

&nbsp;

2. The robot shall be able to recognize a set of pre-defined verbal commands. 

&nbsp;

3. The robot shall be able to take action based on commands given verbally. 

    3.1) The robot shall be able to associate a verbal command with a procedure for drawing a pre-defined object. 

&nbsp;

4. The robot shall have sufficiently precise motor skills to be able to draw a picture.

    4.1) The robot shall be able to draw simple shapes such as a square, rectangle, circle, or right triangle with a consistent size and quality.

    4.2) The robot shall be able to draw a square, rectangle, circle, or triangle such that the beginning and end of the line forming the shape meet. 

    4.3) The robot shall be able to draw a square or rectangle such that the shape has four angles within +/- 1&deg; of 90. 
        
    4.4) The robot shall be able to draw a square with all four sides the same length to within +/- 5mm. 

    4.5) The robot shall be able to draw a circle such that no part of the line defining the circle varies by more than +/- 5% of the radius length in distance from the center. 

    4.6) The robot shall be able to draw a right triangle such that the shape has one 90&deg; (+/- 1&deg;) and two 45&deg; (+/- 1&deg;) angles, and the lengths of the sides adjacent to the 90&deg; angle are the same length to within +/- 5mm. 

&nbsp;

5. The robot shall be able to interact with a person by listening and generating verbal and body language responses.

    5.1) The robot shall be able to reply to a verbal greeting with a verbal response.

    5.2) The robot may be able to reply to a verbal greeting with a wave or similar body language expression consistent with its verbal response. 

    5.3) The robot may be able to stop in the middle of performing any action as soon as possible when it recognizes a new verbal command. 

    5.4) The robot shall be able to notify the person of the consequences for performing a command and give them the opportunity to confirm or cancel it.   

&nbsp;

6. The robot shall be able to draw a picture on a drawing surface (whiteboard) using a writing implement (dry erase marker).

    6.1) The robot shall be able to draw the square, rectangle, circle, or right triangle pictures to within the specifications given in 4 on the specified drawing surface using the specified writing implement. 

&nbsp;

7. The robot shall be able to detect the drawing surface and recognize the drawing boundaries. 

    7.1) The robot shall be able to infer the boundaries of the drawing surface based on the selected method for indicating a valid drawing surface. 

    7.2) The robot shall be able to recognize whether a given command will result in it drawing outside of the boundary and prevent the command from being executed. 

    7.3) The robot will be initially positioned in front of the drawing surface at a distance of _ cm such that its extended drawing arm  is perpendicular to the drawing plane unless the robot is capable of locating and moving to the drawing surface in its environment on its own. 

&nbsp;

## Extensions High Level Requirements:

1. The GPU shall be attached to the robot's body.  (GPU backpack)

2. The robot should be able to move to different locations in the environment. 

    2.1) The robot should be able to move laterally while drawing distinct objects within the picture. 

    2.2) The robot should be able to autonomously generate instructions for how to move to the location of important objects within the environment (e.g. a drawing utensil or the drawing surface). 

&nbsp;

3. The robot should be able to search for and locate a writing implement within its environment.

    3.1) The robot should be able to identify writing implements within 2m of its current position. 

&nbsp;

4. The robot may be able to move to and grab a writing implement identified in its environment.
    
    4.1) The robot may be able to identify the orientation of a writing utensil relative to its hand.

    4.2) The robot may be able to pick up a writing utensil with the correct orientation for drawing.

    4.3) The robot may be able to ask the person to hand it the color they want it to use to draw the next part of the image.  

&nbsp; 

5. The robot should be able to search for and locate the drawing surface in its environment.

    5.1) The robot should be able to identify a drawing surface within 5m of its starting position. 

&nbsp;

6. The robot should be able to move to the location of the drawing surface (whiteboard) and position itself correctly for drawing.

    6.1) The robot should be able to identify the orientation of the drawing surface plane. 

    6.2) The robot should be able to autonomously adjust its position in front of the drawing surface such that it is properly oriented for drawing. 

&nbsp;

7. The robot should be able to distinguish different colored writing utensils (dry erase markers). 

    7.1) The robot should be able to autonomously pick a color to draw part of an image with.

    7.2) The robot's color selection should be able to be overridden by a verbal instruction from the person it is interacting with. 

    7.3) The robot should be able to identify the following colors: black, blue, red, green, brown, purple, yellow.

&nbsp;

8. The robot may be able to re-create line drawings composed of several objects.

    8.1) The robot should to be able to re-create pre-defined line drawings composed of the simple shapes defined in MVP-4.

    8.2) The robot may be able to autonomously partition a pre-composed drawing into distinct objects that can be colored differently. 

    8.3) The robot may be able to receive verbal positioning instructions for a particular object in a multi-object composed drawing directed by the person.

    8.4)  The robot may be able to create line drawings using a CV edge detection algorithm on images captured from its main camera in real time.

&nbsp;

9. The robot may be able to recognize appropriate times to interact with the person during the drawing process and interact accordingly. 

    9.1) The robot may be able to ask qualitative questions about the person's perception of the drawing. 

    9.2) The robot may be able to make contextual decisions on what to say or how to move during the interaction. 

    9.3) The robot may be able to come up with meaningful responses to general questions related to the activity.


