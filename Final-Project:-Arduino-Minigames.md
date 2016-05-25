**Summary:**
For our final project, James and I decided to recreate our game. Initially, we made a dungeon crawling game where users would input commands and travel through levels, having to fight enemies on the way and collect items that may help or harm the player. We found that our game was completely based in Python with no physical or tangible elements in real life for the user to interact with. For our new game we have decided to take a new approach involving both arduino and python, with more emphasis on the tangible Arduino side. This game is minigame based, giving the users commands within the terminal to carry-out by completing tasks on the Arduino. Once a task is complete, a serial signal is sent to the python side of the game to allow the user to move forward through the "levels" and issue the next commands. So far, we have been able to implement 4 levels with four distinct hardware used to complete them. Once the 4th minigame is complete, the game is reset and the player may choose to restart. 

**Types of Minigames:**
* Light sensor manipulation
* Temperture sensor manipulation
* Button input
* Distance sensor manipulation

**Components Used:**
* 1 Light sensor
* 1 Temperture sensor
* 1 Button 
* 1 Echo/Distance sensor
* 1 RGB LED for user feedback
* 1 Piezo buzzer

**Issues:**
One of the major issues with our project came with the sending and receiving of serial messages. Many of the components of the minigame would send messages without a user manipulation, which would throw off the level progression of the player. Another issue is that with multiple components, more wiring was needed than anticipated. This cluttered the breadboard and also the Arduino. The cluttered board was still usable, but not user friendly as it was hard to reach certain components.

**Future Expansion/Improvement:**
Something we hope to see with this type of game in the future would be a dedicated breadboard with soldered attachments and fixed components. Having soldered attachments might help with the cluttered board and fix the position of each component as to not have complications with detached or moving parts. We would also hope to implement a casing for the whole Arduino with components visible. One approach could be to attach a battery and screen to allow for the game to be mobile rather than relying on the use of the computer. 

**Arduino Code:**
`#define echoPin 12`

`int sensorValue = 0;`
`int multiValue = 0;`
`int highR=1023;`
`int lowR=0;`
`int mapped = 0;`
`int ledPin8 = 7;`
`int ledPin7 = 6;`
`int ledPin6 = 5;`
`int ledPin = 4;`
`int switchPin = 13;`
`int switchRead = 0;`
`int counter = 0;`
`int reading = 0;`
`int sensorPin = A0;`


`boolean pressing = false;`


`boolean check = true;`
`boolean check1 = true;`
`boolean check2 = true;`
`boolean check3 = true;`
`boolean check4 = true;`

`void setup() {`
  
`Serial.begin(9600);`
`pinMode(ledPin6, OUTPUT);`
`pinMode(ledPin7, OUTPUT);`
`pinMode(ledPin8, OUTPUT);`
`pinMode(ledPin, OUTPUT);`
`pinMode(switchPin, INPUT);`
`pinMode(trigPin, OUTPUT);`
`pinMode(echoPin, INPUT);`

`}`

`void loop(){`

 `long duration, distance;`
  `digitalWrite(trigPin, LOW);  // Added this line`
  `delayMicroseconds(2); // Added this line`
  `digitalWrite(trigPin, HIGH);`
`//  delayMicroseconds(1000); - Removed this line`
  `delayMicroseconds(10); // Added this line`
  `digitalWrite(trigPin, LOW);`
  `duration = pulseIn(echoPin, HIGH);`
  `distance = (duration/2) / 29.1;`
  
  `if ((distance < 4 )&&(check4==true)) {`

    `Serial.println("Complete 4");`
    `check4=false;`
  `}`

`reading = analogRead(sensorPin);`
`int celsius = reading/2;`
`if((celsius>=30)&&(check3==true)){`
  `Serial.println("Complete 3");`
  `check3=false;`
`}`

  
  `switchRead = digitalRead(switchPin);`
  `//Serial.println(switchRead);`

  `if(switchRead == 1){`
    `pressing = true;`
  `}`

  `if(switchRead == 0 && pressing == true){`
    `pressing = false;`
    `//do something`
    `//counter = counter + 1;`
    `counter++;`
    `Serial.println(counter);`
  `}`

  `if(counter >= 4){`
    `counter = 0;`
  `}`
  `if ((counter == 3) && (check1=true)) {`
    `digitalWrite(ledPin, HIGH);`
    `Serial.println("Complete 2");`
    `tone(8,1000);`
    `check1 = false;`
    `counter++;`
    
  `}`
  `if(counter == 0){`
      `digitalWrite(ledPin, LOW);`
    `}`
`if(multiValue>=60){`
   `digitalWrite(ledPin6, LOW);`
  `digitalWrite(ledPin7, LOW);`
  `digitalWrite(ledPin8, LOW);`
  `noTone(8);`
`}`
`else if((multiValue<60) && (multiValue>=50)){`
  `digitalWrite(ledPin6, LOW);`
  `digitalWrite(ledPin7, LOW);`
  `digitalWrite(ledPin8, HIGH);`
  `noTone(8);`
`}`
`else if((multiValue<50) && (multiValue>=40)){`
  `digitalWrite(ledPin6, LOW);`
  `digitalWrite(ledPin7, HIGH);`
  `digitalWrite(ledPin8, LOW);`
  `noTone(8);`
   
`}`
`else if((multiValue<40) && (multiValue>=30)){`
  `digitalWrite(ledPin6, HIGH);`
  `digitalWrite(ledPin7, LOW);`
  `digitalWrite(ledPin8, LOW);`
   `tone(8,1000);`
`}`
`else`
`{`
  `digitalWrite(ledPin6, HIGH);`
  `digitalWrite(ledPin7, HIGH);`
  `digitalWrite(ledPin8, HIGH);`
  `noTone(8);`
 
`}`

  
`if(multiValue<40 && multiValue>=30 && check==true)`
`{`
   `Serial.println("Complete 1");`
   `check = false;`
`}`
`multiValue= analogRead(A1);`
  `//mapped = map(sensorValue, highR, lowR, 0, 255);`
  `//analogWrite(ledPin, mapped);`
`}`

