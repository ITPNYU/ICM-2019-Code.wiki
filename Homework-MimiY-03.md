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
   * Complete the [Worksheet](https://docs.google.com/document/d/1LDlacrMSbLuFoeU8hsNCnCrKo5QGLkYlDcfXqB4zR5U/edit?usp=sharing)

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
   * Your question here.
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
* Samuel Sords -- [coin face observing the abstract](https://editor.p5js.org/SamuelSords/sketches/1ZMQN9itT)
* Ben Moll -- [Creating Frogger.js](https://wp.nyu.edu/benjaminmoll/creating-frogger-js-midterm-icm-project/),[frogger](https://editor.p5js.org/benjamin-moll/sketches/L46g13nrD)
* Sydney -- [drawing tool](https://editor.p5js.org/meyerss/sketches/lcA9XxmlB)
* Emily -- [Drink Conveyor Belt](https://editor.p5js.org/madebyemily/sketches/sj6SNWexo), [Blog](https://emilyzhaoblog.wordpress.com/2019/10/16/06-objects-arrays/)
* Nok -- [dots](https://editor.p5js.org/nj1144/sketches/XENfEclT2)
* Benben -- [duck hero](https://editor.p5js.org/bf1327/sketches/9ZGMSBX1H)
* Gil -- [click for butterflies](https://editor.p5js.org/gsper/sketches/4paauXy7o)
* Sarah -- [Feed Pizza Rat] (https://editor.p5js.org/sarahliriano/sketches/OqmtKCmwd)
* Sheng -- [Don't forget your umbrella](https://editor.p5js.org/zjsheng0502/sketches/yauKkKUYM)
* Tina -- [Blow Some Kisses](https://editor.p5js.org/falsesugar/sketches/WL8lXV6hh), [Blog Week 06](https://tina.pizza/itp/blow-some-kisses)
* Pablo -- [the most frustrating eraser tool](https://editor.p5js.org/pablomahave/sketches/ifnGuUDlX)
* Rachel -- [Biscuit Time](https://editor.p5js.org/rcc428/sketches/pxfvfegEC)
* Filmon -- [Day&Night](https://editor.p5js.org/filmonabraham/sketches/dSaKCAbco)
* Shannel -- [The Piggy Bank Game](https://editor.p5js.org/Shanneldoshi-NYU/sketches/ILcgN_PCk)
* Mingxi -- [Drum + Serial](https://editor.p5js.org/moremoreismore/sketches/52sb58u5o)
***

## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md)
   * [notBot()](https://editor.p5js.org/icm4.0/sketches/y3grUnV6O)
   * [bounce()](https://editor.p5js.org/icm4.0/sketches/CuLYCYjKA)
   * [rotate()](https://editor.p5js.org/icm4.0/sketches/1BKNALUtf)

* TEST YOURSELF
   - Complete the [Quiz](https://docs.google.com/document/d/15v-1J3pXSpyjFE-UaSHYu5v6cbKdYkDjlcNZcd6JUvg/edit?usp=sharing)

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
   * Your question here
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
* Samuel Sords -- [coin face observing the abstract](https://editor.p5js.org/SamuelSords/sketches/1ZMQN9itT)
* Filmon Abraham -- [Waterfall w/ functions](https://editor.p5js.org/filmonabraham/sketches/kzMmSOZN0k)
* Tina - [Fish in Waves with Functions](https://editor.p5js.org/falsesugar/sketches/ytK_sAC2B), [Interactive Self Portrait with Functions](https://editor.p5js.org/falsesugar/sketches/DPLCHztdF)
* Emily -- [Plaid with Functions](https://editor.p5js.org/madebyemily/sketches/K-SbuFAbc)
* Sydney -- [sunrise slider with functions](https://editor.p5js.org/meyerss/sketches/U_c40ySJv)
* Ben -- [Redrawing Rick](https://wp.nyu.edu/benjaminmoll/redrawing-rick-sanchez-with-objects-arrays-and-functions/),[Rick with Objects](https://editor.p5js.org/benjamin-moll/sketches/UAWVxlzxC)
* Nok -- [Moon](https://editor.p5js.org/nj1144/sketches/DFom7uHk8)
* Shannel -- [eye re-draw](https://editor.p5js.org/Shanneldoshi-NYU/sketches/SGKo42Bs9)
* Sarah -- [Blog: Patterns and Functions] (https://sal5014.wixsite.com/itpblogs/post/icm-week-5-patterns-and-functions)
* Benben -- [pink wave](https://editor.p5js.org/bf1327/sketches/xBqBfrl2d)
* Gil -- [organized face](https://editor.p5js.org/gsper/sketches/Mwc66h96_)
* Rachel -- [pizza time](https://editor.p5js.org/rcc428/sketches/L-v0ldTcz) 
* Pablo --[bouncing snake](https://editor.p5js.org/pablomahave/sketches/t70Bq-etv)
* Mingxi --[Drums](https://editor.p5js.org/moremoreismore/sketches/NKXXfEhrx)
* Sheng --[bouncing](https://editor.p5js.org/zjsheng0502/sketches/YZhDp19ba)

***

## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/04_loops.md)
   * [LeftIsOn Mouse Toggle](https://editor.p5js.org/icm4.0/sketches/0Bx0_CAFg)
   * [Loop as Counter](https://editor.p5js.org/icm4.0/sketches/_J9aAQ_U3)
   * [2 Ways to Do Loops](https://editor.p5js.org/icm4.0/sketches/XgEDSXiWr)
   * [Modulo and Framecount to time stuff](https://editor.p5js.org/icm4.0/sketches/XnT3INK02)
   * [Grid with MouseOver effect](https://editor.p5js.org/icm4.0/sketches/YsZmQqfxJ)
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1SemBVD3GRYnRdtwHPfIdlSbu-x9J3Fb_qCqXRv8n3uA/edit?usp=sharing)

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
   * My checkerboard code works only when rows is less than 10 and I can't figure out why? -Ben
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Mingxi -- [Car Race](https://editor.p5js.org/moremoreismore/sketches/IV4zdoe1I)
   * sydney -- [10PRINT style algorithmic design](https://editor.p5js.org/meyerss/sketches/wd7Cbw-o5)
   * Ben -- [Raving Circles](https://wp.nyu.edu/benjaminmoll/using-for-loops-to-create-repetitive-functions-in-sketches/),[click for a rave](https://editor.p5js.org/benjamin-moll/sketches/0k38dCmvh)
   * Nok -- [15 x 15](https://editor.p5js.org/nj1144/sketches/9T93Kb0kj)
* Shannel -- [Eyes](https://editor.p5js.org/Shanneldoshi-NYU/sketches/SGKo42Bs9)
* Benben -- [MICROCOSMOS](https://editor.p5js.org/bf1327/sketches/n0m2z-bbi)
* Rachel -- [Geometric Patterns](https://editor.p5js.org/rcc428/sketches/h4QrtX2Ch) pw: itpnyu
* Gil -- [scanning pixelator](https://editor.p5js.org/gsper/sketches/uqq6_EKW8)
* Tina -- [Fish in Waves](https://editor.p5js.org/falsesugar/sketches/broDKl1gL), [Blog Week 04](https://tina.pizza/itp/making-waves)
* Emiy -- [Plaid](https://editor.p5js.org/madebyemily/sketches/J5lB_-vVG)
* Pablo -- [Just Another Funky Tuesday Night](https://editor.p5js.org/pablomahave/sketches/THUOGmlvy)
* Sheng -- [mood for icm](https://editor.p5js.org/zjsheng0502/sketches/aTi2LpZk8)
* Sarah -- [loops and repetition] (https://sal5014.wixsite.com/itpblogs/post/week-4-icm-loops-and-repetition)
* Filmon  —  [Waterfall](https://editor.p5js.org/filmonabraham/sketches/bd3dbmMtW)
**

## Week 3
* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/03_interaction.md)
   * [Setting xyspeeds to move towards the mouse only on mousepress](https://editor.p5js.org/icm4.0/sketches/8x3ehT7D8)
   * [Reverse Engineering Bouncing Ball](https://editor.p5js.org/icm4.0/sketches/n3uYKDJFM)
   * [Invisible Rectangle](https://editor.p5js.org/icm4.0/sketches/y6OJRnIwo)
   * [3 Columns](https://editor.p5js.org/icm4.0/sketches/f7Jtt_ckJ)
* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1-BHcjkxzN_y1jto_bNmh8G1X_dlF7Zu-L33hIiDfiqc/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.
   * Tie the above two together and have an interface element control the visual design or behavior of other elements in your sketch.

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

#### Questions ([example questions](Example-Questions))
   * Your questions here.
* Can you make p5 sketches shareable and editable between 2 people? Can you define the Input/Output of the assignment? - Pippa
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Nok, Mingxi -- [The bird](https://editor.p5js.org/moremoreismore/sketches/-i09TNR_5)
   * Ben, Sarah -- [Partner Programming with Sarah Liriano](https://wp.nyu.edu/benjaminmoll/partner-programming-with-sarah-liriano/),["Press me!"](https://editor.p5js.org/benjamin-moll/sketches/Rl4YQchyV)
* Tina, Sean -- [Tina's Blog Week 03](https://tina.pizza/itp/browser-pong), [Browser PONG](https://editor.p5js.org/faslesugar/sketches/5RqAtMFav)
* Benben, Gil --  [Benben‘s blog](https://benbenfan.squarespace.com/week-3-sketch/week-3-icm-sketch-with-gil), [Gil's blog](http://www.gilsperling.com/week-3-shared-interactive-animation/), [ellipses](https://editor.p5js.org/gsper/sketches/mCDG_fUAN)
* Sydney, Rachel -- [week 3](https://www.sydneymeyers.works/computational-media/2019/9/24/week-3), [sunrise slider](https://editor.p5js.org/meyerss/sketches/iLrcBKf-m)
* Shannel, Sammy -- [Joker's Labyrinth](https://editor.p5js.org/Shanneldoshi-NYU/sketches/LByBdTfW0)
* Emily, Filmon -- [Into the Spiderverse](https://editor.p5js.org/filmonabraham/sketches/DDm2CUD1_)
* Sarah, Ben -- [Blog Post] (https://sal5014.wixsite.com/itpblogs/post/variables)
***

## Week 2

* LINKS FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/02_animation.md)
   * [Rectangle with Lines](https://editor.p5js.org/icm4.0/sketches/y8Rz9lriQ)
   * [Start to Bouncing Ball](https://editor.p5js.org/mimi/sketches/7Jxl6lJOn)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1mShOf99VIdJJ8g4fXuQZWAlDoPI7N8Rvd1vHjtlesmA/edit?usp=sharing) Post a url to your answers on the Google Doc.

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
   * Emily -- Can you group multiple shapes together?
   * Sydney -- Is it possible to use noLoop() on a single shape? If not, how does a specific shape inherit a random color without flashing all the different color options?
* Gil - When applying random to colors, it seems like the same colors repeat themselves. Are there better ways to generate randomality?
* Shannel - How to apply one function to multiple elements together?
* Pablo - Is it possible to use different frame rates for different shapes? 

#### Homework Links
   * Boaty McBoatface -- [blog post](https://www.sydneymeyers.works/computational-media), [zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews) -- any other comments
   * Samuel Sords -- [ghost face](https://editor.p5js.org/SamuelSords/sketches/BnZEPkhOX)
   * sydney meyers -- [blog post](https://www.sydneymeyers.works/computational-media/2019/9/16/week-2-1), [pixel portrait week 2](https://editor.p5js.org/meyerss/sketches/P3qsiZlTt)
   * Ben Moll -- [week 2 blog](https://wp.nyu.edu/benjaminmoll/week-2-sketch-redux/)([week 2 sketch](https://editor.p5js.org/benjamin-moll/sketches/YryKs73-b))
   * Nok Jangkamolkulchai -- [blog post](https://nakamolj.wixsite.com/nokj/post/week-2), [week 2 portrait](https://editor.p5js.org/nj1144/sketches/GUZqtXs8f)
   * Mingxi Xu - [illust](https://editor.p5js.org/moremoreismore/sketches/BtO9BxvKC)
* Gil Sperling [blog post](http://www.gilsperling.com/animating-in-code/), [animated portrait](https://editor.p5js.org/gsper/sketches/0ZsygnClS)
* Tina Rungsawang - [blog post](https://tina.pizza/itp/dynamic-portrait), [week 2 portrait](https://editor.p5js.org/faslesugar/sketches/7yH78X9Y3)
* Shannel Doshi - [blog post](https://wp.nyu.edu/shanneldoshi/dairo-in-motion/), [portrait week 2](https://editor.p5js.org/Shanneldoshi-NYU/sketches/N-rmo_CpG)
* Benben Fan -- [blog](https://benbenfan.squarespace.com/week-2-sketch/week-2-sketch-2),[portrait](https://editor.p5js.org/bf1327/sketches/ySig4F12_)
* Zhoujian Sheng - [sketch](https://editor.p5js.org/zjsheng0502/sketches/Ef_EXCzcV)
* Pablo Mahave [Disco Mickey](https://editor.p5js.org/pablomahave/sketches/enS8P2-vn)
* Rachel Costas - [blog](https://www.rachelcostas.com/icm-blog/2019/9/9/week2-byr99), [portrait](https://editor.p5js.org/rcc428/sketches/axvTLhm7M)-- password to blog is itpnyu
* Filmon Abraham - [sketch](https://editor.p5js.org/filmonabraham/sketches/Yvhj8iTWS)
* Emily Zhao - [blog](https://emilyzhaoblog.wordpress.com/2019/09/18/02-animation/), [sketch](https://editor.p5js.org/madebyemily/sketches/CORoNBmc9)
* Sarah Liriano - https://sal5014.wixsite.com/itpblogs/post/icm-week-2




***

## Week 1
* RESOURCES FROM CLASS:
   - [Week 1 Resources](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/01_intro.md)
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
   - [Complete this worksheet](https://docs.google.com/document/d/15sW-mupf93Or4FzsVU1F7cp1cCafs91J5VQoTYihbCc/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2019-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1 - 7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK QUESTIONS: Contribute at least 1 question below.

### Questions | [Examples](Example-Questions)
* your question, your name
* How to delete a stroke for only one shape, without deleting for the whole image，Benben Fan
* How to click and place points rather than guessing coordinates - Ben Moll
* How to add smaller increments to points rather than whole numbers to be exact with coordinates? - Shannel
* Would splice() function for the array be different from pop() function? - Mingxi
* Is there a good website to upload photos so that I could fetch them freely without asking for permission and other barriers - Mingxi 
* In the rect() function, the first two parameters determines the left-upper corner position. Can we change the left-upper corner to the center of the rectangle? - Mingxi
* The code runs even without internet connection; which parts of p5.js are local to the computer and which are online? - Gil
* It seems to run into performance issues pretty quickly, is that the fate of using a browser-based program? Can it be tweaked? - Gil 
* Is there a way to move or rotate a group of items collectively without displacing their placements in relation to each other? - Tina
* How do you use mouseX/mouseY on drawings with multiple coordinate points (like a shapes made with quad or bezier curves)? - Tina  
* Is it possible to view the canvas with a grid like you can on the adobe programs? - Sydney
* Is it possible to tilt an ellipse() function using a base point other than the gravitational center? - Pablo
* Is there a way to merge two shapes into a single solid that can then be colored in? - Pablo
* How do you comment out sections/selections of code? - Emily
* Is there a hotkey/shortcut for the "play" button? - Rachel
* How do you go about making breakpoints so the design is responsive on mobile? - Rachel
* How do you make a symmetrical image without doing all the math?
 

### Add Your Homework
* Boaty McBoatface -- [blog post](url to blog), [zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews) -- any other comments
* Benben Fan -- [Week 1 blog](https://benbenfan.squarespace.com/blog/week-1-assignment-how-computation-applies-to-my-interests),[Sketch](https://editor.p5js.org/bf1327/sketches/z0t6zTWND)
* Nok Jangkamolkulchai -- [Week 1 blog](https://nakamolj.wixsite.com/nokj/post/organization-inspiration-how-to-work-better-throughout-the-day),[self-portrait](https://editor.p5js.org/nj1144/sketches/BbLtX8p3j)
* Ben Moll -- [Week 1 Blog] (https://wp.nyu.edu/benjaminmoll/category/fall-2019/comp-media/), [Rick Sanchez] (https://editor.p5js.org/benjamin-moll/sketches/1Vlc1rTpz)
* Shannel Doshi -- [Week 1 Blog] (https://wp.nyu.edu/shanneldoshi/category/intro-to-computational-media/), [Dairo - p5js avatar] (https://editor.p5js.org/Shanneldoshi-NYU/sketches/yfCNLCxtA)
* Mingxi Xu -- [Blog Post](https://wp.nyu.edu/mingximoremore/2019/09/09/week-1-icm-response/), [Franka](https://editor.p5js.org/moremoreismore/sketches/4BB64Mub-)
* Sydney Meyers -- [blog post](https://www.sydneymeyers.works/computational-media), [pixel portrait](https://editor.p5js.org/meyerss/sketches/d9frdszhy)
* Gil Sperling -- [blog post pt1] (http://www.gilsperling.com/why-computation/), [blog post pt2] (http://www.gilsperling.com/self-portrait-assignment/), [self portrait?](http://editor.p5js.org/gsper/sketches/FYU-proGU)
* Tina Rungsawang -- [Week 1 Blog pt1](https://tina.pizza/itp/2019/9/4/why-computation), [Week 1 Blog pt2](https://tina.pizza/itp/2019/9/11/my-first-computational-sketch), [Self Portrait](https://editor.p5js.org/faslesugar/sketches/q3JrvW3nm)
* Pablo Mahave -- [Blog Post Week 01](http://www.pablomahave.com/portfolio/icm), [p5 Mickey Mouse](https://editor.p5js.org/pablomahave/sketches/MpDBIFAVl)
* Emily Zhao -- [blog post](https://emilyzhaoblog.wordpress.com/2019/09/11/icm-week-1/), [self-portrait](https://editor.p5js.org/madebyemily/sketches/FE4SmHUeW) 
* Rachel Costas -- [blog post](https://www.rachelcostas.com/icm-blog/2019/9/9/week-1), [my portrait](https://editor.p5js.org/rcc428/sketches/8vHUHWAr2) -- password to blog is itpnyu
* Filmon Abraham -- [Blog Post] (https://filmon.myportfolio.com/blog), [MOOO!] (https://editor.p5js.org/filmonabraham/sketches/Yvhj8iTWS)
* Sheng Zhoujian [sketch](https://zs1569.wixsite.com/zhoujian-sheng)
* Sarah Liriano [Blog Post] (https://sal5014.wixsite.com/itpblogs/post/icm-week-1-drawing-with-code) 
* Samuel Sords -- [self portrait](https://editor.p5js.org/SamuelSords/sketches/1ZMQN9itT)

***
