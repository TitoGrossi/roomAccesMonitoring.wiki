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

## 3.	CIRCUIT
The circuit can be seen in the figure below, where the 5V door of the Arduino is connected to the positive bus of and bread board and the ground to the negative bus of the same board. Then, two LDR sensors are connected to different analogical doors and close their paths with a resistor connecting it to the negative bus. On another board, two digital doors are used to connect the Arduino to the laser components, which area always on.

Lastly, the LED light and the buzzer are wired to digital doors. These last two are the informants and, along with the laser modules, are of type output (the program controls them). On the other hand, the LDR sensors are of type input, as they have the task of identifying the quantity of light that reaches them (which informs if the laser beam is reaching them or not). The circuit is represented in the next figure.

![my_model](https://user-images.githubusercontent.com/32743229/89337186-f26afb00-d670-11ea-8b2d-87a1383aff69.png)

## 4.	CODE
Initially, in the global scope, there is the definition of the used doors by some more convenient name:

```
#define pin_outer_sensor_laser 11;
#define pin_inner_sensor_laser 12;

#define pin_outer_sensor A0;
#define pin_inner_sensor A1;

#define pin_ld_light 10;
#define buzzer_alarm 8;
```

Then, some variables that depend on the user of the system (the maximum number of people allowed, the time to wait to turn on the second informant and the amount of difference in the input of the LDR sensors expected between when they are capturing the laser and not capturing the laser) are defined:

```
int max_num_people 2;
unsigned long max_time = 10000;
int difference_natural_light_laser = 150;
```

The setup can be seen below, and does the following steps: 1 – declares that the laser pins are of type output and set them to on (HIGH), which should not be changed; 2 – sets the laser sensor (LDR) pins to input and; 3 – sets the mode of the pins connected to the informants to output.

```
void setup() {
  pinMode(pin_outer_sensor_laser, OUTPUT);
  pinMode(pin_inner_sensor_laser, OUTPUT);
  digitalWrite(pin_outer_sensor_laser, HIGH)
  digitalWrite(pin_inner_sensor_laser, HIGH)

  pinMode(pin_outer_sensor, INPUT);
  pinMode(pin_inner_sensor, INPUT);

  pinMode(pin_ld_light, OUTPUT);
  pinMode(buzzer_alarm, OUTPUT);
}
```

The main loop function initializes the variables used for the logic: previous_state (the state in the previous loop) as ‘n’ (normal), previous_outer (if the outer LDR sensor in the last loop was receiving the laser or not) as 0, previous_inner (same of previous_outer applied to the inner component) as 0, person_counter as 0 and previous_person_counter as 0. All of those are defined statically, so it’s possible to keep track of them in each loop. The last variable is the state, which refers to the previous state, which will still be evaluated for every loop, so it doesn’t need to static.

```diff
void loop() {
+  static char previous_state = 'n';
+  char state;
+  static int previous_outer = 0, previous_inner = 0, person_counter = 0, previous_person_counter = 0;
+  static unsigned long time_num_people_exceeded = 0;
}
```

With all of those defined, the three different scenarios described in section 2 are handled with an switch case statement, evaluating the previous_state variable:

```diff
void loop() {
  static char previous_state = 'n';
  char state;
  static int previous_outer = 0, previous_inner = 0, person_counter = 0, previous_person_counter = 0;
  static unsigned long time_num_people_exceeded = 0;

+  switch (previous_state) {
+    case 'n':
+      get_normal_update(previous_outer, previous_inner, *state);
+      break;
+    case 'i':
+      person_counter = get_comming_in_update(previous_outer, previous_inner, person_counter, *state);
+      break;
+    case 'o':
+      counter = get_comming_out_update();
}
```

Then, we can check to see if something interesting happened with people_counter and (possibly) the time passed since the loop that registered a maximum number of people exceeded. Lastly, the static varibles are updated so that, in the next loop, they represent the previous states. Also, from trial and error, it was observed that the loops were faster then when a object enters the space of the barrier, and that led to two high (about half the difference in the analogical difference of the presence and non-presence of laser) contrasts between the last sensor readings and the current ones, instead of one. Because of that, a delay of 20 miliseconds was added to the loop function, which works much better:

```diff
void loop() {
  static char previous_state = 'n';
  char state;
  static int previous_outer = 0, previous_inner = 0, person_counter = 0, previous_person_counter = 0;
  static unsigned long time_num_people_exceeded = 0;

  switch (previous_state) {
    case 'n':
      get_normal_update(previous_outer, previous_inner, *state);
      break;
    case 'i':
      person_counter = get_comming_in_update(previous_outer, previous_inner, person_counter, *state);
      break;
    case 'o':
      counter = get_comming_out_update();
  }

+  was_over_before = previous_person_counter > max_num_people;
+  is_over_now = previous_person_counter > max_num_people;
+  if (!was_over_before && is_over_now) { // the number of people just extrapolated
+    digitalWrite(pin_ld_light, HIGH);
+    time_num_people_exceeded = millis();
+ }

+  else if (was_over_before && is_over_now) { // The number of people continues higher than allowed
+    if (millis() - time_num_people_exceeded > max_time)
+      digitalWrite(buzzer_alarm, HIGH);
+  }

+  else if (was_over_before && !is_over_now) {
+    digitalWrite(pin_ld_light, LOW);
+    digitalWrite(buzzer_alarm, HIGH);
+    time_num_people_exceeded = 0
+  }

+  // Updating the previous_* variables for the next iteration
+  previous_person_counter = person_counter;
+  previous_state = state;
+  previous_outer = analogRead(pin_outer_sensor);
+  previous_inner = analogRead(pin_inner_sensor);
+  previous_person_counter = person_counter;

+  delay(20);
}
```

The functions called in the switch case statement are simple and can be seen below. The get_normal_update_function needs the previous_outer and previous_inner parameters for comparison. It changes the variable state (by reference), so it is also a parameter of the function, but the pointer to it is the actual interesting value. The change happens, as described in section 2, when there is an event of type 1 (‘i’) or of type 3 (‘o’). As it is known that in the ‘n’ state the two LDR will be capturing the laser beam, it is enough to get only if there was a change from the previous value.

```
char get_normal_update(int previous_outer, int previous_inner, char* state) {
  if (get_change_in_sensor_state(previous_outer, analogRead(pin_outer_sensor), 1))
    *state = 'i';
  else if (get_change_in_sensor_state(previous_inner, analogRead(pin_inner_sensor), 1))
    *state = 'o';
  else *state = 'n';
}
```

The get_comming_in_update function also needs the previous states of the LDR’s and the state is passed by reference again. However, it also needs the person_counter variable as input because it returns the updated counter.

```
int get_comming_in_update(int previous_outer, int previous_inner, int person_counter, char *state) {
  bool received_outer = get_change_in_sensor_state(previous_outer, analogRead(pin_outer_sensor), -1);
  bool received_inner = get_change_in_sensor_state(previous_inner, analogRead(pin_inner_sensor), -1);

  if (!received_outer && received_inner) { // if the person really went in
    person_counter++; // Increase counter
    *state = 'n'; // Change state back to n
  }

  else if (!received_outer && received_inner) // If the person came back out
    *state = 'n';

  else
    *state = 'i';

  return person_counter;
}
```

The get_comming_out_update is really similar to the get_comming_in_update, but implement the rules that apply to the ‘o’ state.

```
int get_comming_out_update(int previous_outer, int previous_inner, int person_counter, char *state) {
  bool received_outer = get_change_in_sensor_state(previous_outer, analogRead(pin_outer_sensor), -1);
  bool received_inner = get_change_in_sensor_state(previous_inner, analogRead(pin_inner_sensor), -1);

  if (received_outer && !received_inner && person_counter > 0) { // if person really went out
    person_counter--; // Decrease counter
    *state = 'n'; // Change state back to n
  }

  else if (received_outer && !received_inner) // If the person came back in
    *state = 'n';

  else
    *state = 'o';

  return person_counter;
}
```

All these side functions use yet another function, which captures the difference in the status of the LDR lights between the last loop and the current one. It revceives 3 parameters (all int), which is the previous analog reading, the current analog reading and a sign (sig). Its job is to compare the two reading and determine if there was a change between the two loops by seeing if the difference between them is high enough.

However, we can determine which type of event we are trying to identify with the last parameter, which is a multiplier for the difference. It only works when the passed parameter is either 1 or -1, and this is enough to check for the 4 different events already described: if we are trying to see if a LDR stops capturing the laser beam, the sig should be 1, as the current reading is higher than the previous one (LDR has fewer resistence when it receives less light). On the other hand, if we are trying to check if a sensor started to capture the laser beam, the sign should be -1. By doing that and passing the read values of the correct sensors, we are able to distinguish between the events and get our expected result.

```
bool get_change_in_sensor_state(int prev, int curr, int sig) {
  if ((curr - prev)*sig > difference_natural_light_laser)
    return true;
  return false;
}
```

## 5.	LIMITATIONS AND CONCLUSION
This system, much like any other, is not perfect has its limitations. One of the most critical ones is that it cannot capture the entrance or leaving of two or more people at once. Because of this, not more than one person should be going through the door at the same time.

However, we can assume that the criticality of notifying a smaller number of people in the room is greater than notifying a higher number (the prior case can endanger people, while the latter may only cause people to rush at the door without real danger to them). Because of this the last condition for the action of decreasing the number of people in the system was added: it only happens if person_counter is greater than 0.

This means that, e.g., if two people enter the room at the same time, but leave the room at different times, the person_counter variable doesn’t go negative, which would mean that the system may be broken forever and cause an accident. The condition makes the trust more reliable on the long run.

Either way, nothing can be done to prevent the system to actually inform a number which is greater than the real one, but this isn’t as dangerous as the first problem described.

***

### REFERENCES
https://www.programmingelectronics.com/an-easy-way-to-make-noise-with-arduino-using-tone/

https://www.circuitbasics.com/arduino-basics-controlling-led/#:~:text=To%20turn%20on%20an%20LED,the%20HIGH%20and%20LOW%20states.

https://maker.pro/arduino/tutorial/how-to-use-an-ldr-sensor-with-arduino#:~:text=First%2C%20you%20need%20to%20connect,Arduino%20is%20as%20given%20below.&text=One%20leg%20of%20the%20LDR,pin%200%20on%20the%20Arduino

Also, circuit drawing was made using fritzing:

https://fritzing.org/