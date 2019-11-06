### Responses | [Link](https://docs.google.com/spreadsheets/d/1O-___AWWF4ik5FmBwu7fw3psj71H1ldFTLycCkxY4kw/edit?usp=sharing)

## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/07_dom.md)
   - [HTML Elements and CSS](https://editor.p5js.org/icm4.0/sketches/tpjJuI7GF)
   - [element.position()](https://editor.p5js.org/icm4.0/sketches/P0S5JQR9M)
   - [input() callback](https://editor.p5js.org/icm4.0/sketches/d8XSq0iK4)

#### Questions ([example questions](Example-Questions))
   - Your questions here

### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/01_pixels.md)
***

## Week 6
### RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   * Arrays in JavaScript | [Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
   * [2 balls, 8 variables](https://editor.p5js.org/icm4.0/sketches/-DX00ZbRi)
   * [2 balls, 2 object literals](https://editor.p5js.org/icm4.0/sketches/9mr-fOah_)
   * [Array of Ball() objects](https://editor.p5js.org/icm4.0/sketches/pKFcdbBLe)

### TEST YOURSELF
   * Complete the [Worksheet](https://docs.google.com/document/d/1F43Bx_yM5G0ZGpSoKJTCJab1vlwlpPTFBa3p8UrM74A/edit?usp=sharing)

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

#### Questions ([example questions](Example-Questions))
   * What is the difference between array and arrayList? --Lulu 
   * How do you make multiple classes, for example, I wanted to make another type of shape that falls from the tops of the screen but wasn't sure how I could use multiple classes without getting all of the variable mixed up? -- Lizzy 
   * Can we go over the 'Extend' chapter? I can't figure out how to get BrowserSync working on my computer. - Pippa
  * How can you make text (or something in general) only appear for a particular interval of time? Use case: have instructions appear for 10 seconds then go away. --Nikhil
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Lulu -- [MY BLOG POST](https://jiaolyuluwebsite.netlify.com/course/icm/post.4/), [CODE OF SKETCH](https://editor.p5js.org/jiaolyulu/sketches/hNSwYbjB5)
   * Dina -- [Sketch](https://editor.p5js.org/dinakhalil1/sketches/yE2RQOihm)
   * Lizzy -- [sketch](https://editor.p5js.org/etc319/sketches/Gf7BDbdBz) [blog](https://www.lizzy-chiappini.com/icm/b7gxcga03di70rdhk61jgx89eqngpp)
* Christina -- [sketch](https://editor.p5js.org/cdacanay/sketches/kvBuIHi__), [blog](http://cdacanay.com/itp-blog)
* Na -- [sketch](https://editor.p5js.org/nanachen/sketches/eOXXDKMmc)
* Wei -- [sketch](https://editor.p5js.org/veronicakang059/sketches/miKNxDWAT),[blog](https://wp.nyu.edu/weikang/icm_week07_midterm-project_-posenet-and-array/)
* Julia -- [sketch](https://editor.p5js.org/notoriousblt/sketches/jESTXS1Nx)
* Wen -- [sketch](https://editor.p5js.org/wenchen1114/sketches/sYwxyjA8a), [BLOG](https://www.kuanwenchen.com/icm/week6-make-the-midterm)
* Nikhil -- [sketch](https://editor.p5js.org/nkumar23/sketches/qmd25CBCH) [blog](https://nikhilkumar.media/blog/2019/10/16/icm-midterm-and-the-never-ending-music-machine)
* Beste -- [sketch](https://editor.p5js.org/bestesaylar/sketches/KrhI9XGGr)
* Cy -- [sketch](https://editor.p5js.org/cyberwitch666/sketches/E8CVwJ_-r)
* Jake -- [sketch](https://editor.p5js.org/lucidprojects/sketches/Cvhy1js_S), [blog](https://jakesherwood.com/blog/icm/consume-the-earth)
* Tianjun -- [sketch](https://editor.p5js.org/Tianjun7777777/sketches/csnKZYeCf)
* Pippa --[sketch](https://editor.p5js.org/prk247/sketches/nuZGJJOYS)


***

## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md)
   * [notBot()](https://editor.p5js.org/icm4.0/sketches/y3grUnV6O)
   * [bounce()](https://editor.p5js.org/icm4.0/sketches/CuLYCYjKA)
   * [rotate()](https://editor.p5js.org/icm4.0/sketches/1BKNALUtf)

* TEST YOURSELF
   - Complete the [Quiz](https://docs.google.com/document/d/1plp_Ga9QRCae8u7n9hI5gXQmBQI2tzlTJjab8JpsZww/edit?usp=sharing)

* DO: The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more): 
     - Reorganize "groups of variables" into objects. | [How to do this.](https://www.youtube.com/watch?v=-e5h4IGKZRY)
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design multiple times with different arguments.
     - If you are feeling ambitious, try embedding a function into an object.

* READ / WATCH
   - [Videos 2.3, 6.1-6.3, 7.1-7.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* Examples
   - [Week 4 Examples](https://github.com/ITPNYU/ICM-2018/blob/master/weeks/04_functions.md)
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

#### Questions ([example questions](Example-Questions))
   * How to combine two functions that should be functioned in setup() and draw() with same variables into one function？
   * can we set up function which returns values with parameters, then it can be used many times in different functions?()----Wei
   * I made a rollover moustache into a function, and drawing a head to put the moustache on a separate function, but no matter how I order these two things - call moustache function before/after draw head function, define moustache function before/after define draw head function - the moustache always seems to be drawing behind the head. How do I get it to draw in front of the head?? -Julia
   * How can I make 4 mouse sensitive 3-d rectangles made up of lines (like my sketch but with 4 3-d squares instead of 1) - Lizzy 
* What's the difference between object and class? – Na
* Adding to that, can we discuss when to have a class with behaviors vs. a function? - Christina

#### Homework Links
   * Tianjun -- [Sketch](https://editor.p5js.org/Tianjun7777777/sketches/1vlR5H9QH)
   * Wen -- [Sketch](https://editor.p5js.org/wenchen1114/sketches/c_2AAA6ri)
   * Na -- [sketch](https://editor.p5js.org/nanachen/sketches/PShen3Bu-)
   * Wei--[sketch](https://editor.p5js.org/veronicakang059/sketches/udDKjTVhf)
   * Lulu--[sketch](https://editor.p5js.org/jiaolyulu/sketches/Aa5mBMEh5)
   * Pippa-- [sketch](https://editor.p5js.org/prk247/sketches/LgQy8RnIp)
   * Julia -- [Sketch](https://editor.p5js.org/notoriousblt/sketches/81nIHVyrG)
   * Lizzy -- [sketch](https://editor.p5js.org/etc319/sketches/OV2YAWGjs)
   * Beste -- [skecth](https://editor.p5js.org/bestesaylar/sketches/n-czMWrlY)
   * Nikhil -- [Sketch] (https://editor.p5js.org/nkumar23/sketches/ZMkvb8N4b)
  * Christina -- [sketch](https://editor.p5js.org/cdacanay/sketches/1e5CUMzLu), [blog](http://cdacanay.com/itp-blog)
   * Jake -- [sketch](https://editor.p5js.org/lucidprojects/sketches/4yqlwS4Pd)
 * Dina -- [Sketch](https://editor.p5js.org/dinakhalil1/sketches/dO8vURp0s)
* Cy -- [sketch](https://editor.p5js.org/cyberwitch666/sketches/ZsHsBimqG)

***

## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/04_loops.md)
   * [LeftIsOn Mouse Toggle](https://editor.p5js.org/icm4.0/sketches/0Bx0_CAFg)
   * [Loop as Counter](https://editor.p5js.org/icm4.0/sketches/_J9aAQ_U3)
   * [2 Ways to Do Loops](https://editor.p5js.org/icm4.0/sketches/XgEDSXiWr)
   * [Modulo and Framecount to time stuff](https://editor.p5js.org/icm4.0/sketches/XnT3INK02)
   * [2 ways to make a grid of cells](https://editor.p5js.org/icm4.0/sketches/MI8vtBcAz)
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1hUmqXuLMlHfv02fF_a2N-oeaR3UxfohCvHiuZo1_mP8/edit?usp=sharing)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

#### Questions ([example questions](Example-Questions))
   * Your questions here.
   * What's the meaning of push and pop in p5.js.
   * How do you make shapes generate and move continuously from the side of the canvas? - Lizzy
   * Can you explain the floor() function? – Na
   * Is it possible to generate a random color inside a loop without making the color blink? – Na
   * My web editor crashes a lot and I have to start my sketch over. Any tips? – Cy
   * How can I work within shades of a color? Can you loop things that are individually drawn out? - Pippa

#### Homework Links
   * Lulu -- [The roof by lulu](https://wp.nyu.edu/jiaolyulu/2019/09/26/the-roof/),  [Code](https://editor.p5js.org/jiaolyulu/sketches/Aa5mBMEh5)
   * Wen -- [blog post](https://www.kuanwenchen.com/icm/week4-make-it-loopy), [Sketch](https://editor.p5js.org/wenchen1114/sketches/tkNDhqxHR)
  * Lizzy --  [sketch](https://editor.p5js.org/etc319/sketches/x3MG3Y2Xj)
   * Tianjun -- [sketch](https://editor.p5js.org/Tianjun7777777/sketches/TEI3daxuv)
   * Na - [sketch](https://editor.p5js.org/nanachen/sketches/PShen3Bu-)
   * Christina -- [blog post](http://cdacanay.com/itp-blog), [sketch](https://editor.p5js.org/cdacanay/sketches/OFC4Pdo49)
* Beste -- [blog](https://www.bestesaylar.com/icm-blog), [sketch](https://editor.p5js.org/bestesaylar/sketches/6Szo8yWtA)
* Wei -- [sketch](https://editor.p5js.org/veronicakang059/sketches/rhpeBrAst),[blog](https://wp.nyu.edu/weikang/imc_week04_nest-loop/)
* Pippa - [sketch](https://editor.p5js.org/prk247/sketches/hfzeVTB1k), [blog](https://www.pippakelmenson.com/icm/2019/10/1/new)
* Nikhil - [sketch](https://editor.p5js.org/nkumar23/sketches/MdCkumy35), [blog](https://nikhilkumar.media/blog/2019/10/1/loops-and-hoops)
* Jake - [sketch](https://editor.p5js.org/lucidprojects/sketches/wRdqc3ajQ), [blog](https://jakesherwood.com/blog/icm/tripout-with-p5js/)
* Cy - [sketch](https://editor.p5js.org/cyberwitch666/sketches/fWRWEFzu_)
* Dina -- [Sketch](https://editor.p5js.org/dinakhalil1/sketches/hUl6F_ap2)
***

## Week 3
* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/03_interaction.md)
   * [Reverse Engineering Bouncing Ball](https://editor.p5js.org/icm4.0/sketches/n3uYKDJFM)
   * [Invisible Rectangle](https://editor.p5js.org/icm4.0/sketches/y6OJRnIwo)
   * [3 Columns](https://editor.p5js.org/icm4.0/sketches/f7Jtt_ckJ)
* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1Guj131uH5DRrZHuKxFiMctWcR5_NO_GIvVy4TIvv_UQ/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff of of your partner's work? You can post together or break off and complete the assignment individually. 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compare to interface elements we'll get for free from the browser.
   * Tie the above two together and have an interface element control the visual design or behavior of other elements in your sketch.

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

#### Questions ([example questions](Example-Questions))
   * When I set up a bouncing ball which will change direction when it hits a moving target, the bouncing ball will stop and "shake" for a while and then moves back.Don't know how to stop the "shaking"------Wei
   * Is there a way to switch back to your original variable values without redefining them again?  -- Jake
   * Also, please please please tell me there is some trick to make translate and rotate make more sense.  I keep loosing my objects when I rotate them and they end up off the canvas. -- Jake

 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Julia & Lu - [Sketch with rollovers and buttons](https://editor.p5js.org/jiaolyulu/sketches/Pre2XQixn)
   * Lizzy & Wen - [Click and Button](https://editor.p5js.org/wenchen1114/sketches/6yeGa_jvh), [LC Blog](https://www.lizzy-chiappini.com/icm/2y2amjx6k9v0iidcpficx7wc1g2wl6), [Wen Blog](https://www.kuanwenchen.com/icm/week3-collaboration)
* Christina & Dina - [Sketch](https://editor.p5js.org/cdacanay/sketches/W1fi5sjSu)
* Nikhil & Beste - [Sketch 1](https://editor.p5js.org/nkumar23/sketches/yRKhFCi50), [Sketch 2](https://editor.p5js.org/bestesaylar/sketches/dvxpZVtKm), [NK Blog](https://hibiscus-okra-bwzb.squarespace.com/config/pages/5d6978d0fbbeca0001143eb0), [B Blog](https://www.bestesaylar.com/icm-blog)
* Wei & Jake-[WK blog](https://wp.nyu.edu/weikang/icm_week03_interaction-gamefight-club/), [Jake blog](https://jakesherwood.com/blog/icm/battle-royale/), [sketch](https://editor.p5js.org/veronicakang059/present/GECAG93dX)
* Na & Pippa - [sketch](https://editor.p5js.org/nanachen/sketches/I2PSevrib), [Na's blog](https://nachen.info/2019/09/24/piano/), [Pippa's blog](https://www.pippakelmenson.com/icm/2019/9/25/new)
* CY & Tianjun - [sketch](https://editor.p5js.org/cyberwitch666/sketches/Stik2Z_7_)

## Week 2

* LINKS FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/02_animation.md)
   * [Rectangle with Lines](https://editor.p5js.org/icm4.0/sketches/y8Rz9lriQ)
   * [Start to Bouncing Ball](https://editor.p5js.org/mimi/sketches/7Jxl6lJOn)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1xsgQKKA5rJSQwWNSjIfNvaqdaVrfBn3rzT3Q7mIb2V0/edit?usp=sharing) Post a url to your answers on the Google Doc.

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

#### Questions ([example questions](Example-Questions))
   * I always can't remember the meaning of my variables. Lulu
   * Why must "let  r=random(255)" be put inside a function, not outside? – Na
   * How to change the rate of the draw function ran per second? The eyebrow in my sketch shaked too anxiously after I put a random function into that.Maybe the problem is with the rate of the random function generate a new random number.
   * How can I embed my P5.js sketch into my squarespace blog? - Pippa
   * What does "Script error.(:line 0)"means? It happens when I set up wrong declares. - Wei Kang
   * How can I make a grid of ellipses disperse in many directions when I move the mouse rather than all moving in unison (as my sketch)? - Lizzy
* Is it possible to initialize variables at the same time? (for example, x, y, i = 0) - Christina
* How do you move multiple shapes towards the mouse without them all converging to the center? - Jake
* How do you use scale() function to enlarge an object(s) over time? - Jake

#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews) -- any other comments
   * Lulu -- [work post](https://wp.nyu.edu/jiaolyulu/2019/09/12/icm-week2/)
   * Wen -- [blog post](https://www.kuanwenchen.com/icm/week2-make-it-move), [work post](https://editor.p5js.org/wenchen1114/sketches/JRPhDLJ-q)
   * Dina -- [Blog post](https://dinashkhalil.wixsite.com/blog/post/icm-week) [Work post](https://editor.p5js.org/dinakhalil1/sketches/jXBBu7Q4o) 
   * Na -- [sketch](https://editor.p5js.org/nanachen/sketches/zXJNJe2bV)
   * Tianjun--[sketch](https://editor.p5js.org/Tianjun7777777/sketches/zyCkYqJzk)
   * Pippa -- [sketch](https://editor.p5js.org/prk247/sketches/PSyn-o7fm), [blog post](https://www.pippakelmenson.com/icm/2019/9/18/new)
   * Wei Kang -- [sketch_week2](https://editor.p5js.org/veronicakang059/embed/6AVH0o5j-),[blog](https://wp.nyu.edu/weikang/imc_week2_conclusion/)
   * Lizzy -- [sketch](https://editor.p5js.org/etc319/sketches/zhHXrByRo) [blog](https://www.lizzy-chiappini.com/icm/n48ykpcmvt5g4ttco1iia1dri9znnt)
* [Julia](https://editor.p5js.org/notoriousblt/sketches/B7YGV7fG4)
 * Beste -- [blog](https://www.bestesaylar.com/icm-blog/2019/9/17/animating-sketch-with-p5js),[sketch](https://editor.p5js.org/bestesaylar/sketches/Fw3zPf9R5)
* Cy Statham -- [sketch](https://editor.p5js.org/cyberwitch666/sketches/ui-ZFnS45), [blog post](https://cyberwitch666.wordpress.com/2019/09/17/computation-and-me/)
* Nikhil Kumar - [sketch](https://editor.p5js.org/nkumar23/sketches/TrnlhCYwT), [blog](https://nikhilkumar.media/blog/2019/9/17/variables)
* Christina Dacanay - [sketch](https://editor.p5js.org/cdacanay/sketches/1e5CUMzLu), [blog](http://www.cdacanay.com/itp-blog)
* Jake Sherwood - [sketch](https://editor.p5js.org/lucidprojects/sketches/EFocZmCyz), [blog](https://jakesherwood.com/blog/icm/harry-the-alien/)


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
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/18ALPMgw0h341iwmsXgmfdnrn_tj9u5RszON4ugDVjrA/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2019-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1 - 7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK QUESTIONS: Contribute at least 1 question below.

### Questions | [Examples](Example-Questions)
* your question, your name
* How to change the size of a triangle?, Dina
* I cannot understand that Why I should write command like ‘fill(0)’ ‘noStroke()’ before the command of ‘rect()’ if I want to change the setting of the rectangle. Lu Lyu
* How to put same elements in sequence without using copy and paste?----Wei Kang
* Is there a way to have a stroke/outline around only part of a shape? -Julia
* Is there a way to have all elements scale in relation to the canvas size? -Christina (I guess map(); will help you a lot! - Wen)
* How do you rotate a shape? – Na (You can use rotate() to rotate it. - Wen)
* Can you do a demonstration about arc? – Na
* How do you fill the shape with pattern or image instead of color? - Wen
* How to control the size of the processing sketch when it is embedded into a website? Can it be realized through some instructions in P5.js? -Tianjun
* Can you talk about when to use Bezier curves and when regular curve functions are better, especially when making custom shapes? - Nikhil
* How does ellipseMode(CENTER); work? - Lizzy (It means that the coordinate point will be set on the center of the ellipse, actually I think it's an easier way to draw an ellipse! - Wen)
* How can you rotate objects and make arcs without PI? Also, why when I move different parts of my drawing around are other aspects moved? - Pippa

### Add Your Homework
* Boaty McBoatface -- [blog post](url to blog), [zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews) -- any other comments
* Lu, Lyu-- https://wp.nyu.edu/jiaolyulu/2019/09/06/icm-week1/
* Wei Kang -- [blog_week1_post](https://wp.nyu.edu/weikang/icm_week01_homework_how-computation-applies-to-your-interests/), [blog_week1_sketchnote](https://wp.nyu.edu/weikang/icm_week01_homework_sketch-note/),[self_portrait](https://editor.p5js.org/veronicakang059/sketches/Fol3DCpcG)
* Beste Saylar -- https://www.bestesaylar.com/icm-blog -- https://editor.p5js.org/bestesaylar/sketches/lSyqxth11
* Dina Khalil -- https://editor.p5js.org/dinakhalil1/sketches/aPcxkoR_6 -- https://dinashkhalil.wixsite.com/blog/post/icm-1
* Julia Campbell - https://editor.p5js.org/notoriousblt/sketches/atWzCoje2
* Kuan-Wen Chen - [drawing](https://editor.p5js.org/wenchen1114/sketches/UxER_Jd6q), [blog post](https://www.kuanwenchen.com/icm/week-1)
* Christina Dacanay- [sketch](https://editor.p5js.org/cdacanay/sketches/Qdb3rpi1r), [blog post](http://www.cdacanay.com/itp-blog/2019/9/4/week1-pcom), [response](http://www.cdacanay.com/itp-blog/2019/9/8/response-computation)
* Na Chen - [drawing](https://editor.p5js.org/nanachen/sketches/43zmqaH49), [documentation](https://nachen.info/2019/09/08/sketch/), [blog](https://nachen.info/2019/09/08/why-icm-week-1/)
* Cy Statham [drawing](https://editor.p5js.org/cyberwitch666/sketches/aiEBBOqoP), [blog post](https://cyberwitch666.wordpress.com/2019/09/08/why-computational-media/)
* Lizzy Chiappini [drawing](https://editor.p5js.org/etc319/sketches/KHxaYIaYh), [blog post 1](https://www.lizzy-chiappini.com/icm/how-does-computation-apply-to-my-interests), [blog post 2](https://www.lizzy-chiappini.com/icm/sketch-drawing-experience)
* Tianjun Wang-- https://wp.nyu.edu/vessel/2019/09/06/icm-homeworkweek1/
* Nikhil Kumar [sketch](https://editor.p5js.org/nkumar23/sketches/JujD9a_vr), [intro blog](https://nikhilkumar.media/blog/2019/9/9/kmtj9u3hm3wsj32st2uum0np1tlqvs), [sketch process blog](https://nikhilkumar.media/blog/2019/8/30/creating-a-static-drawing-in-p5js)
* Pippa Kelmenson - [drawing](https://editor.p5js.org/prk247/sketches/PSyn-o7fm), [reflections & computation](https://www.pippakelmenson.com/icm/2019/9/7/new)
* Jake Sherwood [sketch](https://editor.p5js.org/lucidprojects/sketches/z-1j6o7f3), [intro blog](https://jakesherwood.com/blog/icm/computation/), [sketch process blog](https://jakesherwood.com/blog/icm/back-side-of-the-moon/
),  [general icm blog](https://jakesherwood.com/blog/icm/)

***

## Week 4
* RESOURCES FROM CLASS:
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1hUmqXuLMlHfv02fF_a2N-oeaR3UxfohCvHiuZo1_mP8/edit?usp=sharing)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

#### Questions ([example questions](Example-Questions))
   * Your questions here.
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments