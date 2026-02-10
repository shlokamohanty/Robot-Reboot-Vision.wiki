## Notes from Readings

## Imperfect Robotic Interaction

During my last project, I realised that when there is a button and the mousePressed function on p5.js, while pressing the button, the mousePressed got activated. So I decided to explore that for the imperfect robotic interaction assignment. The three exchanges that I made were the ellipse and the imperfect position and color dectection, then when you press the button, the mousePressed function is activated, and the mousePressed in itself.

`var capture;`

`let vScale = 20;`

`let startingPoint = vScale / 2;`

`var r = 0;`

`var g = 0;`

`var b = 0;`

`function startCamera() {`

  `capture = createCapture(VIDEO);`

  `capture.hide();`

`}`

`function setup() {`

  `// capture = createCapture(VIDEO);`

  `createCanvas(windowWidth, windowHeight);`

  `portButton = createButton("start camera");`

  `portButton.position(10, 10);`

  `portButton.mousePressed(startCamera);`

`}`

`function mousePressed() {`

  `saveFrames('frame', 'png', 1, 1);`

`}`

`function draw() {`

  `if (capture) {`

    `image(capture, 0, 0, windowWidth, windowHeight);`

    `capture.loadPixels();`

  `if (capture.pixels.length > 0) {`

      `var pixels = capture.pixels;`

      `for (var y = 0; y < height; y++) {`

        `for (var x = 0; x < width; x++) {`

          `var index = (x + y * capture.width) * 4;`

          `r = pixels[index + 0];`

          `g = pixels[index + 1];`

          `b = pixels[index + 2];`

  `}`
        `noStroke();`

        `fill(r, g, b);`

        `ellipse(mouseX, mouseY/2, mouseY/4, mouseY/4);`

        `}`

      `} `

`}`

  `fill(0);`

  `text("click to save frames.", width/2, height-24);`

`}`

[Link to sketch](https://editor.p5js.org/shlokamohanty/full/uvbLthzcr)