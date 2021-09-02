"Comprehensive repository of notes on research and development, together with experimental results and other data, maintained throughout the project."

# Week 1
## Day 1 (16 Aug)

### Deliverables
1. Researched on various kind of syringes and their properties
2. Getting started with the proposal
3. Researched on the efficiency between magnetic stirring verse ultrasonic cleaner for cleaning of syringes
4. Researched on smart features that can be adopted into the solution
5. Sketched storyboard
6. Created meeting minutes

### Gathering found
1. Magnetic Stirrer is more efficient as compared to an ultrasonic cleaner for cleaning of plastic syringes as plastic syringes will tend to absorb some of the ultrasonic power, lessening the cleaning action.
2.  Plastic Syringes melts at 176.667 degree celsius.


## Day 2 (17 Aug)
### Deliverables
1. Drafted project schedule (Gantt Chart)
2. Presented storyboard
3. Discussion on proposal

### Gathering found
1. The team internally picked the best two storyboards out of the five storyboards

## Day 3 (18 Aug)
### Deliverables
1. Conduct quality function deployment
2. Finalise on the selected design
3. Discussion with Professors on needfindings
4. Trying out on Telegram Notification - Python

### Gathering found
1. Device is safe to touch when temperature is below 48 degrees
2. Based on WHO (world health organisation), bacterial can be rapidly eliminated at a temperature of 65 degree celsius and above
3. There is a total of 25 patients in the nursing home from the given slides (NGT_Nursingexample_compressed.pdf)

## Day 4 (19 Aug)
### Deliverables
1. Presented findings and conducted discussion based on the answer received from the nursing staffs
2. Scrapped off ultrasonic cleaner and magnetic stirrer approach due to "Gathering Found Point 3", team decided to adopt partitioning concept with water pump
3. Crafted PowerPoint Slides for presentation on Day 05
4. Updated quality function deployment document and the user requirements
5. The team updated the 2D & 3D design of the prototype
6. The team estimated the dimension of the prototype
7. The team estimated the cost of implementing the prototype between the given equipments and the ideal equipments

### Gathering found
1. Nursing staff prefer to be notified by phone text message once the washing process is completed
2. Milk feeds, crushed medications, liquids are inserted into the syringe, there are no large particles
3. Nursing staff usually wash/rinse syringes separately due to infection control practices/policies in the hospital
4. The nursing staff will want the cost to below a baby bottle sanitizer

## Day 5 (20 Aug)
### Deliverables
1. Market Research
2. Lit Review from Darmady, et al article
3. Linked humidity sensor to RPi

### Gathering found
1. After careful analysis, the team decided to drop camera component as it is good to have but not essential for a MVP product
2. Changes of touchscreen from 2.8inch model to another model. As the 2.8inch model will take up all the pins. Leaving no pins for servomotor and humidity sensor
3. Humidity sensor will give random data at times. Need remove outliners and getting the median data

# Week 2
## Day 6 (23 Aug)
### Deliverables
1. Magnetic Reed Switch
2. Thoughts on justification for ML, Price, Safety and Figures
3. Linked up servomotor with RPi

### Gathering found
1. Magnetic reed switch is a better solution in replacement for the infrared or ultrasonic sensor in detecting the door status.

## Day 7 (24 Aug)
### Deliverables
1. Gathered training and testing data from the initial plastic prototype
2. ML usage of three features (Humidity, Temperature and Elapsed Time) produce output of fan speed and whether if the syringes are dry.
3. Saving of machine learning model via pickle library
4. Wrap around of machine learning model to function

### Gathering found
1. Learned linear regression and multiple regression algorithms are not suitable for our dataset
2. Learned from Professor Lawrence and scikit-learn webpage, support vector machine - SVC is the preferred algorithm to use 

## Day 8 (25 Aug)
### Deliverables
1. Linked up magnetic reed switch
2. Linked up relay module (Software side)
3. Merging of software components

### Gathering found
1. There is a need for usage of interruption concept with the magnetic reed switch, in the event if the user opens the door knot, it should cease all activities (Drying, washing...etc.)


## Day 9 (26 Aug)
### Deliverables
1. Sawing of acrylic sheets
2. Hot glue acrylic sheets to form the hard prototype
3. Touch up on program main logic code

### Gathering found
1. Learned the proper way of sawing acrylic sheets
2. Tkinter, GUI python library does not allow while loop as itself is already in a main loop
3. Doing loops or time.sleep will result in the graphical user interface to hang unless implements multi-threaded or multiprocessing feature

## Day 10 (27 Aug)
### Deliverables
1. Team done testing and video recording of 
2. Gathered dataset from the hard prototype for machine learning - Support Vector Machine
3. Worked on data visualization created various scatter plots (Temp vs Humidity), (Humidity vs Elapsed Time), (Temp vs Elapsed Time)...etc.

### Gathering found
1. Learned the timing to wash, dry and sterilise syringes in an acrylic compartment


# Week 3
## Day 11 (30 Aug)
### Deliverables
1. Filmed videos for Machine Learning, Graphical User Interface, Notifications and Safety Mechanism
2. Getting started on video editing
3. Familiarise with HD Movie Maker software 

### Gathering found
1. Our team machine learning prediction is capable to produce the correct classification in less than a split second.

## Day 12 (31 Aug)
### Deliverables
1. Getting started on Report writing for CS portion
2. Filming powerpoint presentation video
3. Video edits for powerpoint presentation video

### Gathering found
1. Team thought of a slogan for the video - 'iSplash, you rest'

## Day 13 (1 Sept)
### Deliverables
1. Revamped GUI and ML Video
2. Report writing - Budget Overview 
3. Report writing - Computer Specification
4. Dismantled prototype and return of equipment to engineering teammate

### Gathering found
1. Important key points need to be presence in the demonstration video (E.g. Safety, Space, Time, Ease of Usage...etc.)
2. Gained further insights from Professor James on the report writing



## Day 14 (2 Sept)
### Deliverables
1. Wrapping up on Report Writing and Logbook

### Gathering found
1. N.A.


## Day 15 (3 Sept)
### Deliverables
1. Return of hardware components
2. Report and logbook submission

### Gathering found
1. Understand the pros and cons of other team prototypes
2. Inspired by other team prototypes, learned ways of improving the team's prototype