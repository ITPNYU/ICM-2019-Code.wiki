## Guidelines
A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).

## How to turn in your homework assignments

[Use this form](https://docs.google.com/forms/d/e/1FAIpQLSdBQnIG1jz9gOMxdAOyJ1TolASfFgKkW1nB4b7SKlDZaNMQ5Q/viewform) to turn in your homework assignments.

Assignments are due _before class at 2PM_ each week. This is so I have time to look over your assignments before class! Keeping in mind that I want you to succeed, and that the material can sometimes be challenging, I absolutely prefer tentative work to work that is turned in late.

[Homework Responses](https://docs.google.com/spreadsheets/d/1kZQRzkIsmLauc0AMITXUMnJ78SjYrFLVDGnRTTKDKZQ/edit?usp=sharing)
***
## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/07_dom.md)
   - [HTML Elements and CSS](https://editor.p5js.org/icm4.0/sketches/tpjJuI7GF)
   - [element.position()](https://editor.p5js.org/icm4.0/sketches/P0S5JQR9M)
   - [input() callback](https://editor.p5js.org/icm4.0/sketches/d8XSq0iK4)


### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/01_pixels.md)

### DO
   - Spend some time cleaning up and documenting your midterm project. This will probably include:
      - Title
      - Brief written description
      - Visual Documentation: sketch running online, images, video, etc.
      - References: links to related projects, code samples, etc.
      - Source code (please cite your sources in the code comments)
   - Write a blog post exploring what you've learned about computation in the first half of ICM. Revisit your first blog post for ICM about how computation applies to your interests. Spend some time thinking about computation can be applied in other ways. Can computation be harmful to you? Can it help you be more creative?

***

## Week 6
### RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   * Arrays in JavaScript | [Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
   * [Worksheet 4, Q1](https://editor.p5js.org/cassie/sketches/o1BNxvSyJ)
   * [Random Lines](https://editor.p5js.org/cassie/sketches/j7V1BpuFf)
   * [Storing Mouse Positions](https://editor.p5js.org/cassie/sketches/tFL7wI5-N)
   * [Bouncing balls, with arrays](https://editor.p5js.org/cassie/sketches/ck4ZvnpQJ)
   * [Bouncing balls, with classes](https://editor.p5js.org/cassie/sketches/i00yWkK18)

### TEST YOURSELF
   * Complete the [Worksheet](https://docs.google.com/document/d/18d42OQSbtOrqKNKLThMNtqwRM6QzNMFPEfnA0SkxSek/edit?usp=sharing)

### DO: 
   * Next week you will be presenting your own assignments. Time limit is 5 minutes. Be prepared to point out 3 things in your sketch and how they're working. (e.g. Here's a loop, it's limit is being set by the mouse. This doohicky is an object and I have an array of 100 of them. They flicker and change color and when I click, I flip a boolean to make them start and stop flickering.)
   * Design a sketch in an object-oriented fashion. Follow these steps and see how far you get (even just doing the first couple steps is ok!)
      1. Make one single object with just variables.
      1. Put one or more functions in the object.
      1. Try manually making two objects.
      1. Duplicate the object using an array and make as many as you like!
   * If you are already working with classes/objects and arrays:
      1. Re-organize / break-down your classes into the "smallest functional units" possible.
      1. Try different ways to have your objects "communicate" with each other in some way.
   * In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);
  
  // A single object
  apple.chop();
  // Another object
  orange.peel();
  
  // Calling a function on all of the objects in an array
  for (var i = 0; i < grapes.length; i++) {
    grapes[i].pluck();
  }
}
```

### READ / WATCH
   * [Videos 8.1-8.10](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX) 
   * [More resources from syllabus](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/07_dom.md)
   * p5.dom section of Chapter 13.4-13.6 in Getting Started with P5.js

### Examples
   * [Video Examples](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/08)
   * [Getting Started with p5.js Chapters 13_05 + 13_06](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)
***

## Week 5
* RESOURCES FROM CLASS:
  * [Bouncing Ball with functions](https://editor.p5js.org/cassie/sketches/cvy1VZLEw)
  * [Transitioning Rectangles, in class](https://editor.p5js.org/cassie/sketches/31DhzXDjb)
  * [Transitioning Rectangles, with transformations](https://editor.p5js.org/cassie/sketches/fPxmFy8TI)

* TEST YOURSELF
   - Complete the [Quiz](https://docs.google.com/document/d/1NNN0oP9c6Odmn3pHmW7prV3BlNDtC1agA9SBK2tnCwU/edit?usp=sharing)

* DO: The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more): 
     - Reorganize "groups of variables" into objects.
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design multiple times with different arguments.
     - If you are feeling ambitious, try embedding a function into an object.

* READ / WATCH
   - [Videos 6.1-6.3, 7.1-7.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* Examples
   - [Week 4 Examples](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/04_functions.md)
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

***
## Week 4
* RESOURCES FROM CLASS:
  * [Ellipse Button](https://editor.p5js.org/cassie/sketches/na2S2JrOk)
  * [Bouncing Ball](https://editor.p5js.org/cassie/sketches/A0tjRfFEd)
  * [mousePressed() vs mouseIsPressed](https://editor.p5js.org/cassie/sketches/SDNzi24TP)
  * [Line of Circles](https://editor.p5js.org/cassie/sketches/i0NRFN2_Y)
  * [Lines to Cursor](https://editor.p5js.org/cassie/sketches/eQUO8ocPc)
  * [Nested for loops - Numbered Grid](https://editor.p5js.org/cassie/sketches/UGnogSLmh)
* EXTRA RESOURCES:
  * [Transitioning Rectangles](https://editor.p5js.org/cassie/sketches/RiGGJSzhk)
  * [Random Grid](https://editor.p5js.org/cassie/sketches/Z0KkVoczb)
  * [10PRINT](https://editor.p5js.org/cassie/sketches/rytKJZdFQ)
  * [Transformations in for loop](https://editor.p5js.org/cassie/sketches/0ZVXnvI_4)
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1OwmJ2b63Ceb3b-eUmKKb6H7Cd33oILr1jr-wH6evOdQ/edit?usp=sharing)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)
***
## Week 3
* RESOURCES FROM CLASS:
   * [Using map() with color and rotation](https://editor.p5js.org/cassie/sketches/diDwAmMv0)
   * [One Press Button](https://editor.p5js.org/cassie/sketches/E6UXvwUts)
   * [mouseIsPressed Button](https://editor.p5js.org/cassie/sketches/wAIXzHevZ)
   * [Left-Right Mouse Color](https://editor.p5js.org/cassie/sketches/zjyphTL1p)
   * [frameCount Timing](https://editor.p5js.org/cassie/sketches/bAVFFPy8a)
   * [mouseIsPressed Button with Bounds](https://editor.p5js.org/cassie/sketches/OV6EolbS8)
* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1s31JBlhR1Zwpu4cCoKThef3hv2eZ5CLHPiFW1VY9Uhg/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff of of your partner's work? You can post together or break off and complete the assignment individually. 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compare to interface elements we'll get for free from the browser.
   * Tie the above two together and have an interface element control the visual design or behavior of other elements in your sketch
   * **GROUPS**
      * Ashwita and Sam
      * Patrick and Jan
      * Will and Neta
      * Cy and Douglas
      * Erkin and Lanni
      * Ruixuan, Fernando, and Name (Atchareeya)


* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

***

## Week 2

* LINKS FROM CLASS:
   * [Week 2 Resources](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/02_animation.md)
   * [Curve (Catmull-Rom) Applet](https://www.desmos.com/calculator/552cpvzfxw)
   * [Bezier Curve Applet](https://www.desmos.com/calculator/cahqdxeshd)
   * [p5 Playground](http://yining1023.github.io/p5PlayGround/)
   * [Trigonometry Primer](https://processing.org/tutorials/trig/)
   * [Trigonometry and Polar Coordinates Video](https://www.youtube.com/watch?v=znOBmOrtz_M)
   * [Bees and Bombs](https://twitter.com/beesandbombs)
   * From UCLA DMA Interactivity Class
     * [Stefanie](https://editor.p5js.org/projects/rJeiGshC)
     * [Sara](https://editor.p5js.org/projects/rkVOQTZ1e)
     * [Deborah](https://editor.p5js.org/projects/ByWsKUj0)
     * [Rachel](https://editor.p5js.org/projects/Hk35-Meyg)

* CRITIQUE ASSIGNMENTS:
  * Will, Erkin

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1AWYBS96e9tzFkoU523Xi0aZ9CYyyDXmn5479gv6HM0s/edit?usp=sharing) Post a url to your answers on the Google Doc.

* DO: 
Create a sketch that includes (all of these):
  * One element controlled by the mouse.
  * One element that changes over time, independently of the mouse.
  * One element that is different every time you run the sketch.
  * e.g. Try refactoring your Week 1 HW by removing all the hard-coded numbers except for createCanvas(). Have some of the elements follow the mouse. Have some move independently. Have some move at random. 
  * e.g. Do the above but change color, alpha, and/or strokeWeight instead of position. 
  * Or do something completely different!

* WATCH, READ, RUN CODE:
   * Videos
      * Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | [Get Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Getting Started with p5: 
      * Read Chapters 5 (Response). | [Get Code](https://github.com/lmccart/gswp5.js-code)

***

## Week 1
* RESOURCES FROM CLASS:
   - [Class 1 Notes](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/01_intro.md)
   - [Does your language shape you?](https://www.nytimes.com/2010/08/29/magazine/29language-t.html)
   - [History of Programming Languages](http://www.pfnp.me/wp-content/uploads/2012/11/programming-language-history2.png)
   - [Influence Map of Programing Languages](https://www.google.com/search?q=influence+map+of+programming+languages&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjWzoju_5TdAhVyhuAKHeuiAQMQ_AUICigB&biw=1468&bih=960#imgrc=t_LPqMzom08u_M:)
   - [Popular Languages Today](https://www.computerscience.org/resources/computer-programming-languages/)
   - [The Brilliance of Dwarf Fortress](https://www.nytimes.com/2011/07/24/magazine/the-brilliance-of-dwarf-fortress.html?_r=0)
   - [Introduction to the p5 Editor](https://www.youtube.com/watch?v=x1rJJRVTpAI&feature=youtu.be)

* SET UP:
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](https://editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/12xKyVb4mMofeW1IKQNiUCcVYrhPr6KWqxofpv4a53r4/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2019-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1 - 7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

