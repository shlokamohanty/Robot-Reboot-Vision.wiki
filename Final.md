For the final, I started off by trying to make two beam bots. The idea was that they are called 'Love Bugs' and they move toward eachother with one bug emitting IR radiation and one bug receiving IR radiation using IR photodiodes. I asked Tom on Thursday for IR emitters and receivers, but those ones didn't work too well. I was referencing https://www.electronicwings.com/arduino/ir-communication-using-arduino-uno for designing my circuit. However, I didn't have BC547 transistor, and the manner in which I was designing my circuit it wasn't working out. 

So, I decided to stop following the circuit diagram and wire it up in the simplest manner possible, the way in which you set up LEDs on an Arduino, and in doing so I was able to get the circuit to work. 

![IMG_9747](https://github.com/user-attachments/assets/d9090d1e-7e73-485c-a047-75c3a84c040b)

I used an oscilloscope and interchanged an LED and an IR emitter photodiode, and in doing so I was able to look at how the wavelengths changed and based on that I could infer whether the circuit was working or not. I initially tried to connect an emitter photodiode without a resistor and I ended up burning it, which made me realise that it requires much less power in comparison to a LED.

![IMG_9766](https://github.com/user-attachments/assets/c573ef2f-80f0-4da1-9540-d54de02b104f)

Then I found this 3D model online, https://www.thingiverse.com/thing:3106990 , and I used the 3D printer in the shop to make multiple iterations of the ladybug which fits best with the circuit. I had to 3D print simultaneously before I even finished soldering my circuits because I was running short on time and depending on the size of the ladybugs, the 3D prints took about 2 to 4 hours each and you can only make one print at a time with the 3D printers at the Shop.

![IMG_9769](https://github.com/user-attachments/assets/22773b22-5786-40ed-9e46-5f49fa20b364)

After figuring out the communication between IR emitter photodiode and IR receiver photodiode, I started prototyping the circuit. I decided to work with Haptic motors, because, I realised with servo motors, I would require more power supply, which would increase the weight. Instead, haptic motors seemed easier to work around. I coded the haptic motor like an LED. Initially, the `HIGH` and `LOW` setting did not work. I realised I couldn't directly connect a Haptic motor to digital pins like an LED, they need to be directly connected to power rails. So, I did so, and used 2N3904 transistors to control to current flow, so they the haptic motors would slow down on the `LOW` setting. 

I initially coded it in such a manner, that the code would keep counting the number of button presses. If the number of button presses are even then the bug would move toward the other bug. If the number of button presses are odd then the bug would move away from the other bug. 
The initial idea was that the Haptic motors would be used to move the bugs around. However, that wasn't possible because the bug was really heavy. So, instead I decided to move the wings of the bug.

![IMG_9763](https://github.com/user-attachments/assets/38c24fb5-d4c9-4737-a076-0fc5c643014b)
![IMG_9762](https://github.com/user-attachments/assets/b309aefe-a6b2-4be8-af24-51bd87af8bcb)
![IMG_9767](https://github.com/user-attachments/assets/3a366138-0704-4a17-83d2-e2c530f4fef8)

[Youtube Documentation](https://youtu.be/Yu10kUXxr48)