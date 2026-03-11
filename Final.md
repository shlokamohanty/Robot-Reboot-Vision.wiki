For the final, I started off by trying to make two beam bots. The idea was that they are called 'Love Bugs' and they move toward eachother with one bug emitting IR radiation and one bug receiving IR radiation using IR photodiodes. I asked Tom on Thursday for IR emitters and receivers, but those ones didn't work too well. I was referencing https://www.electronicwings.com/arduino/ir-communication-using-arduino-uno for designing my circuit. However, I didn't have BC547 transistor, and the manner in which I was designing my circuit it wasn't working out. 

So, I decided to stop following the circuit diagram and wire it up in the simplest manner possible, the way in which you set up LEDs on an Arduino, and in doing so I was able to get the circuit to work. 


![IMG_9746](https://github.com/user-attachments/assets/38b52a5e-cad3-4402-b36c-a9a59bee46df)

![IMG_9747](https://github.com/user-attachments/assets/d9090d1e-7e73-485c-a047-75c3a84c040b)

I used an oscilloscope and interchanged an LED and an IR emitter photodiode, and in doing so I was able to look at how the wavelengths changed and based on that I could infer whether the circuit was working or not. I initially tried to connect an emitter photodiode without a resistor and I ended up burning it, which made me realise that it requires much less power in comparison to a LED.


![IMG_9769](https://github.com/user-attachments/assets/22773b22-5786-40ed-9e46-5f49fa20b364)
![IMG_9767](https://github.com/user-attachments/assets/3a366138-0704-4a17-83d2-e2c530f4fef8)

![IMG_9766](https://github.com/user-attachments/assets/c573ef2f-80f0-4da1-9540-d54de02b104f)

![IMG_9763](https://github.com/user-attachments/assets/38c24fb5-d4c9-4737-a076-0fc5c643014b)
![IMG_9762](https://github.com/user-attachments/assets/b309aefe-a6b2-4be8-af24-51bd87af8bcb)

