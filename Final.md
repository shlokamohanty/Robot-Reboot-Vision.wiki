For the final, I started off by trying to make two beam bots. The idea was that they are called 'Love Bugs' and they move toward eachother with one bug emitting IR radiation and one bug receiving IR radiation using IR photodiodes. I asked Tom on Thursday for IR emitters and receivers, but those ones didn't work too well. I was referencing https://www.electronicwings.com/arduino/ir-communication-using-arduino-uno for designing my circuit. However, I didn't have BC547 transistor, and the manner in which I was designing my circuit it wasn't working out. 

So, I decided to stop following the circuit diagram and wire it up in the simplest manner possible, the way in which you set up LEDs on an Arduino, and in doing so I was able to get the circuit to work. 

![IMG_9747](https://github.com/user-attachments/assets/d9090d1e-7e73-485c-a047-75c3a84c040b)

I used an oscilloscope and interchanged an LED and an IR emitter photodiode, and in doing so I was able to look at how the wavelengths changed and based on that I could infer whether the circuit was working or not. I initially tried to connect an emitter photodiode without a resistor and I ended up burning it, which made me realise that it requires much less power in comparison to a LED.

![IMG_9766](https://github.com/user-attachments/assets/c573ef2f-80f0-4da1-9540-d54de02b104f)

Then I found this 3D model online, https://www.thingiverse.com/thing:3106990 , and I used the 3D printer in the shop to make multiple iterations of the ladybug which fits best with the circuit. I had to 3D print simultaneously before I even finished soldering my circuits because I was running short on time and depending on the size of the ladybugs, the 3D prints took about 2 to 4 hours each and you can only make one print at a time with the 3D printers at the Shop.

![IMG_9769](https://github.com/user-attachments/assets/22773b22-5786-40ed-9e46-5f49fa20b364)

After figuring out the communication between IR emitter photodiode and IR receiver photodiode, I started prototyping the circuit. I decided to work with Haptic motors, because, I realised with servo motors, I would require more power supply, which would increase the weight. Instead, haptic motors seemed easier to work around. I coded the haptic motor like an LED. Initially, the `HIGH` and `LOW` setting did not work. I realised I couldn't directly connect a Haptic motor to digital pins like an LED, they need to be directly connected to power rails. So, I did so, and used 2N3904 transistors to control to current flow, so they the haptic motors would slow down on the `LOW` setting. 

***
Code for one of the bugs

`const int buttonPin = 2;`

`const int motorPin1 = 9;`

`const int motorPin2 = 8;`

`int buttonState = 0;`

`int num = 0;`

`int buttonPresses = 0;  `

`void setup()`

`{`

  `pinMode(motorPin1, OUTPUT);`

  `pinMode(motorPin2, OUTPUT);`

  `pinMode(buttonPin, INPUT_PULLUP);`

  `Serial.begin(9600);`

`}`

`void loop() {`

  `int val1 = analogRead(0);`

  `int val2 = analogRead(1);`

  `buttonState = digitalRead(buttonPin);`

  `Serial.println(val2);`

  `delay(200);`

  `num = val1 - val2;`

  `if (buttonState == LOW) {`

    `buttonPresses++;`

    `Serial.println(buttonPresses);`

    `}`
  `// flap more toward the bug`

  `if (buttonPresses % 2 == 0 && num < 0) { `

    `digitalWrite(motorPin1, HIGH);`

    `digitalWrite(motorPin2, HIGH);`

    `} else if (buttonPresses % 2 != 0 && num < 0) {`

  `// flap less away the bug`

  `digitalWrite(motorPin1, LOW);`

  `digitalWrite(motorPin2, HIGH);`

    `} else if (buttonPresses % 2 == 0 && num > 0) {`

      `digitalWrite(motorPin1, HIGH);`

      `digitalWrite(motorPin2, HIGH);`

    `} else {`

      `digitalWrite(motorPin1, HIGH);`

      `digitalWrite(motorPin2, LOW);`

    `}`

  `if (buttonPresses == 100) {`

    `buttonPresses = 0;`

  `}`

`}`

***
Code for the other bug

`const int ledPin1 = 12;`

`const int ledPin2 = 11;`

`void setup() {`

  `// put your setup code here, to run once:`

  `pinMode(ledPin1, OUTPUT);`

  `pinMode(ledPin2, OUTPUT);`

  `Serial.begin(9600);`

`}`

`void loop() {`

  `// put your main code here, to run repeatedly:`

  `digitalWrite(ledPin1, HIGH);`

  `digitalWrite(ledPin2, HIGH);`

`}`

I initially coded it in such a manner, that the code would keep counting the number of button presses. If the number of button presses are even then the bug would move toward the other bug. If the number of button presses are odd then the bug would move away from the other bug. 
The initial idea was that the Haptic motors would be used to move the bugs around. However, that wasn't possible because the bug was really heavy. So, instead I decided to move the wings of the bug.

![IMG_9763](https://github.com/user-attachments/assets/38c24fb5-d4c9-4737-a076-0fc5c643014b)
![IMG_9762](https://github.com/user-attachments/assets/b309aefe-a6b2-4be8-af24-51bd87af8bcb)
![IMG_9767](https://github.com/user-attachments/assets/3a366138-0704-4a17-83d2-e2c530f4fef8)

[Youtube Documentation](https://youtu.be/Yu10kUXxr48)

Reflection: I really enjoyed working on this midterm. I wish, I started working on it earlier so I could have had a finished project, but, I plan on developing my skills, and focus more on BEAM robotics.