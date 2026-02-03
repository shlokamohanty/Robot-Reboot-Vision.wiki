## Notes from Readings

The Automatons of Yesteryear
* Idea of human needing to play god and create a man from metal parts stretches back to da Vinci's "mechanical knight"
* Early robots were designed to perform crowd pleasing tricks.
* The unbounded imagination and deluded thinking of early robot makers, believing in the possibility of the technology of their time, laid the groundwork for today's research

Are We Automating Racism?
* Lack of concern for how the past shapes the present
* Are design processes impacting much more consequential technologies?
* There are systemic issues in the process of design
* How does a machine know what is salient?
* Human subjectivity is imbedded right into the data itself
* Are you only accountable to your clients or also the larger body politic?

## Build a custom POV of a BOT that uses Digital Imaging Processing.

In the class, we saw how the two LDR voltage divider circuit. I wanted to use that and try and build a camera. I wanted to use multiple LDRs to build the camera, but, instead I decided to use two LDRs, making it into a crude 2 pixel camera which acts as a POV of a BOT that uses digital imaging processing. I specially wanted to have the colors in grayscale, so whatever values that I got from the LDR, I mapped it to (0, 255). 

I initially tried to make a voltage divider circuit, like the one that we saw in class, using this schematic.

<img width="973" height="564" alt="Screenshot 2026-01-30 at 4 06 54 PM" src="https://github.com/user-attachments/assets/2bcf5e62-0803-4648-b80f-b6f4d15fe54f" />

However, that didn't work out because, the manner in which I had wired it up, one analog input pin from the microcontroller was recording the change in both the photoresistors.

So I separately connected both the photoresistors to two different Analog input pins.
![IMG_9283](https://github.com/user-attachments/assets/83d011ec-4bd9-4d00-b968-7eaff0d442ec)

I was initially wondering why both the photoresistors recorded different readings, and then I realised that it is probably because the LDR itself might be producing noise.
***

Arduino Code:

`int photoresistor1 = 0;`

`int photoresistor2 = 0;`

`void setup() {`

  `// put your setup code here, to run once:`

  `Serial.begin(9600);`

`}`

`void loop() {`

  `// put your main code here, to run repeatedly:`

  `photoresistor1 = analogRead(A0);`

  `photoresistor2 = analogRead(A1);`

  `photoresistor1 = map(photoresistor1, 90, 950, 0, 255);`

  `photoresistor2 = map(photoresistor2, 400, 1050, 0, 255);`

  `Serial.print(photoresistor1);`

  `Serial.print(',');`

  `Serial.print(photoresistor2);`

  `Serial.println();`

`//   if (photoresistor1 > photoresistor2) {`

`//     Serial.println("left to right");`

`// } else if (photoresistor1 < photoresistor2) {`

`//     Serial.println("right to left");`

`// }`

`}`

***

p5.js Code:

`// Serial port elements:`

`let port;               // the serial port`

`let reader;             // port reader object`

`let writer;             // port writer object`

`let keepReading = true; // keeps the listenForSerial loop going`

`let serialReadPromise;  // Promise for the listenForSerial function`

`const chunkedReadings = [];`

`const chunkSize = 3;`

`// let recording = false;`

`// the DOM elements that might be changed by various functions:`

`let portButton;   // the open/close port button`

`let timestampDiv;`

`let numBands = 2;`

`// let trash_setting;`

`// initialize to visible defaults so draw() has valid values before serial data arrives`

`let pixel1 = 0;`

`let pixel2 = 0;`

`// array to put the readings from the sensors into:`

`let readings = new Array();`

`let readings_list = new Array();`

`function preload() {`

`}`

`function keyPressed() {`

  `if (key === 's') {`

    `saveFrames('frame', 'png', 5, 2);`

  `}`

`}`

`function setup() {`

  `createCanvas(windowWidth, windowHeight);`

  `portButton = createButton("Open port");`

  `portButton.position(10, 10);`

  `portButton.mousePressed(openClosePort);`

`}`

`function draw() {`

  `noStroke();`

  `fill(pixel1);`

  `rect(0, 0, width / 2, height);`

  `fill(pixel2);`

  `rect(width / 2, 0, width / 2, height);`

  `stroke(0);`

  `fill(0);`

  `text("Press s to save frames.", width/2, height-24);`

`}`

`////////////////////`

`async function openClosePort() {`

  `// if the browser supports serial:`

  `if ("serial" in navigator) {`

    `// if the port exists, it's likely open. Close it:`

    `if (port) {`

      `// set keepReading false to stop the listenForSerial loop:`

      `keepReading = false;`

      `// stop the reader, so you can close the port:`

      `reader.cancel();`

      `// wait for the listenForSerial function to stop:`

      `await serialReadPromise;`

      `// close the serial port itself:`

      `await port.close();`

      `// change the button label:`

      `portButton.html("open port");`

      `// clear the port variable:`

      `port = null;`

    `} else {`

      `// if the port is null, try to open it:`

      `try {`

        `// pop up window to select port:`

        `port = await navigator.serial.requestPort();`

        `// set port settings and open it:`

        `await port.open({ baudRate: 9600 });`

        `// enable the listenForSerial loop:`

        `keepReading = true;`

        `// start the listenForSerial function:`

        `serialReadPromise = listenForSerial();`

        `// change the button label:`

        `portButton.html("Close port");`

      `} catch (err) {`

        `// if there's an error opening the port:`

        `console.error("There was an error opening the serial port:", err);`

      `}`

    `}`

  `}`

`}`

`async function sendData(data) {`

  `// if the port's open and readable:`

  `if (port) {`

    `if (port.readable) {`

      `// initialize the writer:`

      `writer = port.writable.getWriter();`

      `// convert the data to be sent to an array:`

      `var output = new TextEncoder().encode(data);`

      `// send it, then release the writer:`

      `writer.write(output).then(() => writer.releaseLock());`

    `}`

  `}`

`}`


`async function listenForSerial() {`

  `// while the port is open and keepReading is true:`

  `while (port.readable && keepReading) {`

    `// initialize the reader:`

    `reader = port.readable.getReader();`

    `try {`

      `// read incoming serial buffer:`

      `const { value, done } = await reader.read();`

    `// convert the input to a text string:`

    `let inString = new TextDecoder().decode(value);`

    `// use the serial data:`

    `let readings = split(inString, ',').map(Number);`

    `if (readings.length >= numBands) {`

      `let valid = true;`

      `for (let item of readings) {`

        `if (isNaN(item) || item === 0) {`

          `valid = false;`

          `break;`

        `} else {`

          `// portOpened = true; `

          `pixel1 = readings[0];`

          `pixel2 = readings[1];`

          `console.log('pixel1: ' + pixel1 + ' pixel2: ' + pixel2);`

        `}`

      `}`

    `}`

  `} catch (error) {`

    `// if there's an error reading the port:`

    `console.log('error: ', error.toString());`

  `} finally {`

    `// once the read is done, release the reader.`

    `// this enables other functions to run port.close():`

    `reader.releaseLock();`

  `}`

`}`

`}`

***

<img width="1440" height="786" alt="Screenshot 2026-02-02 at 7 01 58 PM" src="https://github.com/user-attachments/assets/a486669f-7f22-4f4c-9bdc-fdfbc00b7949" />

<img width="1435" height="783" alt="Screenshot 2026-02-02 at 8 58 57 PM" src="https://github.com/user-attachments/assets/3a52a36a-47fb-4df3-acd2-661ebaa3b02c" />


Link to video documentation:
[Video](https://youtu.be/uR31ppBkkig)