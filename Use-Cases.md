## Use Case 1: Manipulating Writing Implement

#### Flow of Events:
* Obtain writing implement
* Hold Writing Implement
* Perform actions

### Use Case 1.1: Hold Writing Implement

#### Flow of Events:
* Determine if writing implement present
* Determine if writing implement position correct
* Close hand


### Use Case 1.1.1: Close Hand

#### Flow of Events:
* Trigger close hand action in NAO SDK


### Use Case 1.2: Ask for Writing Implement

#### Flow of Events:
* Generate question
* Speak question
* Await person to put writing implement in hand
* Hold Writing Implement


### Use Case 1.3: Pickup Writing Implement (opt)

#### Flow of Events:
* Scan Environment 
* Identify Writing Implement
* 


---

## Use Case 2: Draw Picture

#### Flow of Events:
* Determine what is supposed to be drawn
* Identify steps to create drawing
* Execute drawing steps

### Use Case 2.1: Draw Line

#### Flow of Events:

### Use Case 2.2: Draw Square

#### Flow of Events:

### Use Case 2.3: Draw Rectangle

#### Flow of Events:

### Use Case 2.4: Draw Circle

#### Flow of Events:

### Use Case 2.5: Draw Right Triangle

#### Flow of Events:

---

## Use Case 3: Speak 

#### Flow of Events:

---

## Use Case 4: Scan Environment

#### Flow of Events:
* Scan the drawing surface
* Detect and recognize the drawing boundaries
* Adjust position in front of drawing surface for proper drawing


--- 

## Use Case 5: Identify Object

#### Flow of Events:
* Identify and recognize  writing implement
* Identify and recognize the drawing surface

### Use Case 5.1: Identify Writing Implement

#### Flow of events:
* Recognize the writing implement's colors
* Pick a color for a writing implement

---

## Use Case x: Listen for Command

#### Flow of Events:
* Listen for command to be given
* Raise Event when command heard
* Continue listening for next command

---

## Use Case xx: Raise Event

#### Flow of Events:
* Create event body
* Raise event on broker

---