---
title: Team Block Diagram
---

## Introduction: Team Block Diagram for HaMaLoYa Team 104
The block diagram follows the wheel and spoke design, with subsystem 2 - Logan's block - acting as the center of the wheel. The design is set up so there can be two sensors to detect a drowsy driver and two actuators to alert the user. The first subsystem is a photoresistor, detecting how light the surrounding area is. This will help the device detect nighttime as to avoid false alerts during the day. The second subsystem has an accelerometer to detect any jerky motions, like a driver falling asleep. The third subsystem uses a speaker to make a loud noise and keep the driver awake. The final subsystem uses a motor to cause haptic feedback and wake the user up. The wheel and spoke design was chosen so there can be two different checks with the sensors before both actuators go off at the same time.

The ribbon connections are numbered based on which spoke of the wheel they connect. There were some revisions in connections made after production and testing of each subsytem. Connection 1 is between Hannah's and Logan's boards, with an analog signal going through pin 7. Connection 2 is between Logan's and Matthew's boards, with a digital signal going through pin 3 from Logan to Matthew's pin 2. Connection 3 is between Logan's and Yazmin's boards, with a digital signal going through pin 4 from Logan's redundancy header to Yazmin's extra GPIO header. All pin 8's are connected to a unified ground to keep the system from short circuiting.

## Team Decision Making Process
Our goals for the board communication was to be as simple as possible. We have faced enough individual challenges in each of our boards that complicating the design was simply not a good idea. Adding more points of failure in the form of analog or signal communication would have been a tedious and difficult goal. We decided to opt for a simple +5V digital signal to use for our communication. This would simplify all our software along with making sure that everything worked properly together when finished. It would also allow the debug buttons to easily mimic the input or output for each board.

## List of top 5 Changes
(REPLACE THIS SECTION WITH ANSWER Numbered list of the top 5 biggest changes to your software design since the software proposal. Include several sentences for each change describing the issue and how you resolved it. Use the UML diagrams above to support the discussion. )


## Block Diagram Image


<img width="2063" height="464" alt="image" src="https://github.com/user-attachments/assets/752acafd-160b-4243-906e-94b8c95264ff" />





## Markdown
[Download the zipped Draw.io source files here](https://github.com/user-attachments/files/35990643/block_diagram.zip)




## Team Connection Tables

_**Table 1.0**: Team connection between Hannah and Logan_

| Pin | From | To | Type | Description |
| :------: | :----: | :----: | :----: | :----: | 
| 1 | - | - | 0V - 5V Digital | Not used | 
| 2 | - | - | 0V - 5V Digital | Not used | 
| 3 | - | - | 0V - 5V Digital | Not used |  
| 4 | - | - | 0V - 5V Digital | Not used | 
| 5 | - | - | 0V - 5V Digital | Not used | 
| 6| - | - | 0V - 5V Analog | Not used | 
| 7 | Hannah (RA1) | Logan(RA0) | 0V - 5V Analog | Photoresistor output <br> signal |  
| 8 | GND | GND | GND | GND | GND | 


_**Table 1.1**: Team connection between Logan and Matthew_

| Pin | From | To | Type | Description |
| :------: | :----: | :----: | :----: | :----: | 
| 1 | - | - | 0V - 5V Digital | Not used |  
| 2 | -| Matthew (RA4) | 0V - 5V Digital | Motor activation <br> signal |  
| 3 | Logan (RD2) | - | 0V - 5V Digital | Motor activation <br> signal | 
| 4 | - | - | 0V - 5V Digital | Not used | 
| 5 | - | - | 0V - 5V Digital | Not used | 
| 6| - | - | 0V - 5V Analog | Not used | 
| 7 | - | - | 0V - 5V Analog | Not used |  
| 8 | GND | GND | GND | GND | 


_**Table 1.2**: Team connection between Logan and Yazmin_

| Pin | From | To | Type | Description |
| :------: | :----: | :----: | :----: | :----: | 
| 1 | - | - | 0V - 5V Digital | Not used |  
| 2 | - | - | 0V - 5V Digital | Not used | 
| 3 | - | - | 0V - 5V Digital | Not used |  
| 4 | Logan (RF1) | Yazmin (RB2) | 0V - 5V Digital | Speaker activation <br> signal | 
| 5 | - | - | 0V - 5V Digital | Not used |
| 6| - | - | 0V - 5V Analog | Not used | 
| 7 | - | - | 0V - 5V Analog |  Not used | 
| 8 | GND | GND | GND | GND | GND | 
