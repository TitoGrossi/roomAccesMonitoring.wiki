# Welcome to the roomAccesMonitoring wiki!
## 1.	INTRODUCTION AND OBJECTIVES
This project has the purpose of building a system that evaluates the number or people in a room by checking continuously if a person has entered or left it through a passage, like a door.
For the detection of the events, the concept of a photoelectric barrier was used, where a laser model is constantly emiting a laser and a LDR light-sensor can capture its presence or non-presence. Those two states determine, in consequence, the non-presence (prior state) or presence (latter state) of a person in the door.
If a given maximum number of people is in the room at a given time we also need to alert it somehow. When the number of people in the room goes back to the maximum allowed, however, we can stop warning. If, however, the number of people does not go back to normal when a certain amount of time passes, we need to emphasize it somehow, making use of a more critical equipment to warn that something is not right.
## 2.	LOGIC
Because we need to have a sense of direction when someone is at the door (to check if a person who is passing through the door is entering or leaving the room), two photoelectric barrier were used, one that can be placed in the outer border of the door and one that is placed in the inner border. To achieve this, there are four events that need to be handled for updating the counter on the software:
* Event 1- the receiver of the outer photoelectric barrier stops capturing the laser;
* Event 2- the receiver of the outer photoelectric barrier starts capturing the laser;
* Event 3- the receiver of the inner photoelectric barrier stops capturing the laser and;
* Event 4- the receiver of the inner photoelectric barrier starts capturing the laser.

Because the four events are dependent on previous states (e.g. laser was being received and now it is not in the outer barrier), previous knowledge for both the components must be always stored. Also, those events must translate into three different states: either no one is at the door, a person is entering the room or a person is leaving the room.
For that, we need to define those states, which follow these rules:
*  both the components are identifying the laser, no one is at the door and nothing is happening (state ‘n’);
* no one was at the door in the previous checking (previous state was ‘n’) and currently the outer component is not receiving the laser anymore, then someone is entering the room (state ‘i’) and;
* no one was at the door in the previous checking (previous state was ‘n’) and currently the inner component is not receiving the laser anymore, then someone is leaving the room (state ‘o’).

With this, wee can handle those states separately, and identify what can happen in each of them. Firstly, if the last state is state ‘n’, three things can happen: someone starts entering the room, which is determined by a difference between the current status of the outer barrier from the previous one, and the status is set to ‘i’; someone starts leaving the room, which is similar to the previous event, but when it happens to the inner barrier, and the status is now ‘o’ or; the two barriers don’t change their behavior and the status remains as ‘n’.

On the other hand, if the last state is ‘o’, either the person who is at the door finishes the “go through” process or he/she goes back in. The first case is determined by the event 4 when the outer component is already capturing the laser (no-presence of human), and, when verified, it should increase the people counter and return the state back to ‘n’. The second one is only an inversion of the barriers on the first case, and it only returns the state back to ‘n’.

Finally, if the current status is ‘i’, we do the opposite of the status ‘o’, checking to see if there was an event 2 when the inner component is already capturing the laser beam, describing that a person has left the room. In this case, the counter must decrease by one and the state should be set back to ‘n’. Again, as with the ‘o’ state, a person can give up on trying to enter them room, which does nothing to the counter and just sets the state to ‘n’. This is defined by an event 4 with no events happening with the outer barrier. An example of a change of state can be seen in the image below.

![example_of_states](https://user-images.githubusercontent.com/32743229/88324172-abd4e280-ccf9-11ea-8a76-90ae2ba66617.PNG)

> A person starts entering the room (event that is identified when the state is 'n' or normal (left figure, when no one is at the door) and the outer laser stops reaching the LDR sensor.

After analyzing and going through all those things, it is possible that a change in one of the informants occurs. If, e.g., the counter just reached the count of the maximum number of people allowed plus 1, the system informs that something is wrong and starts a counter. After some time is passed, if the number of people has not reached what it is allowed, the other informant turns on.

The only other interesting thing to the software is when the number of people goes from maximum allowed plus 1 to maximum allowed, which turns off both informants. The informants chosen were a LED light (first) and a piezo buzzer (second).

## CIRCUIT
The circuit can be seen in the figure below, where the 5V door of the Arduino is connected to the positive bus of and bread board and the ground to the negative bus of the same board. Then, two LDR sensors are connected to different analogical doors and close their paths with a resistor connecting it to the negative bus. On another board, two digital doors are used to connect the Arduino to the laser components, which area always on.

Lastly, the LED light and the buzzer are wired to digital doors. These last two are the informants and, along with the laser modules, are of type output (the program controls them). On the other hand, the LDR sensors are of type input, as they have the task of identifying the quantity of light that reaches them (which informs if the laser beam is reaching them or not). The circuit is represented in the next figure.

![my_model](https://user-images.githubusercontent.com/32743229/88325162-19354300-ccfb-11ea-8e9b-192a0f28ecf2.png)

continua.