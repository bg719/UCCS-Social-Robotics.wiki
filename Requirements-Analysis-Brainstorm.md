*Rephrase using shall/should (shall = mandatory, should = desired)*

1. *“Shall” is used only when application of a procedure is mandatory.*
2. *“Should” is used only when application of a procedure is recommended.* 
3. *“May” and “need not” are used only when application of a procedure is optional.*
4. *“Will” indicates futurity and never indicates any degree of requirement for application of a procedure.*

## MVP High Level Requirements:

1. The robot needs to be able to hold a writing utensil. 

2. The robot needs to understand a set of pre-defined commands. 

3. The robot needs to take action based on commands given verbally. 

4. The robot needs to have sufficiently precise motor skills to be able to draw a picture.

    4.1) The robot needs to be able to draw simple shapes such as a Circle, Square, Triangle, Rectangle.
    
    * Indicate the complexity of the drawing that needs to be produced

5. The robot needs to interact with a person by listening and generating verbal/body language responses.

6. The robot needs to be able to draw a picture on a drawing surface (whiteboard) using a writing implement (dry erase marker).

7. The robot needs to be able to detect the drawing surface and know the drawing boundaries. 

## Extensions High Level Requirements:

1. The robot needs to be able to move to different locations in the envirnonment. 

2. The robot needs to know search for, locate, and grab a writing implement from its environment.

    2.1) The robot needs to be able to identify the orientation of a writing utensil relative to its hand and pick it up accordingly.

    2.2) The robot needs to be able to automatically pick a color to draw part of an image with.

    2.3) The robot's color selection needs to be able to be overridden by a verbal instruction from the person it is interacting with. 

    2.4) *Potential: The robot needs to ask the person to hand them the color they want it to use to draw the next part of the image.*

3. The robot needs to be able to search for, locate, and move in front of the drawing surface (whiteboard).

4. The robot should be able to distinguish different colored writing utensils (dry erase markers). 

5. The robot needs to be able to re-create line drawings.

    5.1) The robot needs to be able to re-create pre-generated line drawings.

    5.2) The robot needs to be able to partition a drawing into distinct sections that can be colored differently. 

    5.3) The robot needs to be able to receive positioning instructions for a particular object in a multi-object composed drawing.

    5.4) *Potential: The robot needs to be able to create line drawings using a CV edge detection algorithm of images which it sees in real time.*

6. The robot needs to recognize appropriate times to interact with the person during the drawing process and interact accordingly. 

7. The GPU must be attached to the robot's body.  (GPU backpack)
