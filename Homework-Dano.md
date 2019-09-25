
## Week 3
* RESOURCES FROM CLASS:
   * [Bouncing Ball with Paddle and a bunch of constants](https://editor.p5js.org/dano/sketches/wjo-sTm-W)
   * [A Star a Second, millis and variable to keep track of time](https://editor.p5js.org/dano/sketches/2lff2pUsE)
   * [Three Card Monty, For Loop and Constant and Flag Variable](https://editor.p5js.org/dano/sketches/vJT5hkjwX)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1IoaINe_PLIpepVdF3mnVCjzx_OSXhMN0irbrHhj-fik/edit#heading=h.tlq3p91juy7m)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Try to arrange to work for one-half hour, shoulder to shoulder with the partner listed below. You can continue to work together and post together or break off and complete the assignment individually. 
   * Make a Game
   * OR Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compare to interface elements we'll get for free from the browser. Have an interface element control the visual design or behavior of other elements in your sketch.
   * OR Make an algorithmic drawing. (One example is 10 PRINT, see also: my version of 10PRINT example). Make your interface element control the appearance or behavior of the algorithmic design.
OR Do anything that pleases you that has both variables and if statements (and maybe a for loop?).
   * OR do anything that pops into your head that uses an if statement.

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

#### Try Pair Programming 

    * Boo Song -- Kevin Lee
    * Sohaila Mosbeh -- Monni Qian 
    * Leo Ouyang -- Hanyi Zhang 
    * Nicole Ginelli -- Caren Ye 
    * Sherry Liu --  Fanyi Pan 
    * Hyunseo Lee ---Ruiqi Wang 

#### Questions ([example questions](Example-Questions))
   * How to start a new page with clicking a button? Monni.
   ** Maybe have modes in your draw loop by inventing a mode variable.
```

let mode = "page1";
function draw(){
  if (mode == "page1"){
     //draw some stuff
  }else if (mode == "page2"){
     //draw other page
  }
}

function mousePressed(){
   mode = "page2";
}
```
 
#### Homework Links
* Nicole Ginelli -- [Week 3](https://editor.p5js.org/nginelli/sketches/6kbm4shUc), [Maze Fail](https://editor.p5js.org/nginelli/sketches/6kbm4shUc)
* Monni Qian -- [Week 3: Pair Programming](https://xinyueq.wordpress.com/portfolio/week-3-tree/), [Trees with Sohaila](https://editor.p5js.org/monniqian/sketches/0fwu7Pvde)
* Sohaila Mosbeh -- [Tree_W/Monni](https://www.sohailamosbeh.com/post/_drag), [Tree_W/Monni_Group Project](https://editor.p5js.org/soh-bot/sketches/t_09tf680)
* Caren Ye -- [Week3-bouncing-ball-game](https://www.carenwenqingye.com/post/week3-bouncing-ball-game), [Catch that egg](https://editor.p5js.org/caren.y/sketches/ENdpanNGt)
* Boo Song --[week3](https://www.chunsongdesign.com/week03icm), [charging spider](https://editor.p5js.org/boosong/sketches/RqeyJSy2k)
* Kevin Lee -- [Week3](https://www.wawastudio.design/computational-media/2019/9/25/week-3), [WALL-E](https://editor.p5js.org/kevinhb92/sketches/43SVtbMQo)
* Leo Ouyang -- [Week 3 – Conditionals](https://leoouyang.com/itp/icm/week3), [Feed Gumball!](https://editor.p5js.org/leoyouyang/sketches/2Ezajwspn)
* Hyunseo Lee -- [Week03](https://wordpress.com/block-editor/post/hyunseo100.wordpress.com/122), [Pandalikesbamboo](Link to Sketch)
* Hanyi Zhang -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
* Fanyi Pan -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
* Sherry Liu -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
* Ruiqi Wang -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)



## Week 2

* LINKS FROM CLASS:
   * [Week 2 Resources](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/02_animation.md)
   * [Dist function](https://editor.p5js.org/dano/sketches/j3VqUQJoW)
   * [Random Rain with Alpha Background](https://editor.p5js.org/dano/sketches/xUQuA4e7W)
   * [Moving Ball](https://editor.p5js.org/dano/sketches/V_HZnr_NN)



* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1odLp6z_5cLW-B3eHI_7c-m0-t3haMAT8bgIXn9g_32Y/edit#heading=h.gjdgxs) Post a url to your answers on the Google Doc.

* DO: 
Create a sketch that includes (all of these):
  * One element controlled by the mouse.
  * One element that changes over time, independently of the mouse.
  * One element that is different every time you run the sketch.
 
  * e.g. Maybe change color, alpha, and/or strokeWeight instead of position. 
  * Or do something completely different!

* WATCH, READ, RUN CODE:
   * Videos
      * Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | [Get Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Getting Started with p5: 
      * Read Chapters 5 (Response). | [Get Code](https://github.com/lmccart/gswp5.js-code)

#### Questions ([example questions](Example-Questions))
   * Is there a way to use the mousePressed function as a play button? Restarting the animation very time I click on it- Sohaila
       * Maybe you could call the setup function again?
```
function mousePressed(){
 setup(); 
}
```
   * I noticed that writing "print()" in the code could make the print window of the browser pop up. What's the magic behind this? -- Leo  
       * yes print() without something in it like print("Hey") will bring up print options to print the screen.  Some people prefer the native javascript console.log("hey") to the simplified p5 print().

#### Homework Links

* Nicole Ginelli -- [Week 2](https://www.notion.so/nicoleginelli/Class-2-b9e498076f864d0a8d1cfed6db340deb), [color painter](https://editor.p5js.org/nginelli/sketches/kAkrBxzWg)
* Monni Qian -- [Week 2](https://xinyueq.wordpress.com/portfolio/week-2-varibles/), [Kent's Live Show](https://editor.p5js.org/monniqian/sketches/MgoGslKRD)
* Sherry Liu -- [Week22](https://sherryliulxy.wixsite.com/itp2019/week-2-flying-in-the-sky), [Flying in the sky](https://editor.p5js.org/sherryliulxy/sketches/7auZZgTzP) -- any other comments
* Sohaila Mosbeh -- [Try,trip and try again](https://www.sohailamosbeh.com/post/try-trip-and-try-again), [Trip](https://editor.p5js.org/soh-bot/sketches/49OkhYBWD) 
* Caren Ye -- [Week2-animation](https://www.carenwenqingye.com/post/week2-animation), [color dynamics](https://editor.p5js.org/caren.y/sketches/ebydp4K4z) -- any other comments
* Hanyi Zhang -- [Blog Week2](https://www.hanyizhang.com/itp-blog), [Smile Week 2](https://editor.p5js.org/Hanyi/sketches/oyC1Iu_C9)
* Boo Song --[accidental](https://www.chunsongdesign.com/week02icm), [play with random mess](https://editor.p5js.org/boosong/sketches/ywdecZwyv) 
* Kevin Lee -- [LOGOmation](https://wawastudio.design/computational-media/2019/9/16/week-2), [LOGO_2](https://editor.p5js.org/kevinhb92/sketches/HjVyMQ4jc)
* Leo Ouyang -- [Week 2 – Variables](https://leoouyang.com/itp/icm/week2), [Gumball's Happiness Score](https://editor.p5js.org/leoyouyang/sketches/V0aTbRuRc)
* Fanyi Pan -- [Week2:In and out of control](https://fanyipan.wordpress.com/2019/09/18/week-2-in-and-out-of-control/), [In and out of control](https://editor.p5js.org/pan-code/sketches/ra_j6NYLb) -- any other comments
* Hyunseo Lee -- [Week02](https://wordpress.com/block-editor/post/hyunseo100.wordpress.com/108), [starrynight](https://editor.p5js.org/hyunseo100/sketches/Pd7YkeKuS) -- any other comments
* Ruiqi Wang -- [Week 02](https://www.ruiqi.work/itp), [Space](https://editor.p5js.org/rw1693/sketches/VxwpGZfcx) -- any other comments


## Week 1
* RESOURCES FROM CLASS:
   - [Class 1 Notes](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/01_intro.md)
   - [Forming Questions](https://web.cs.ucdavis.edu/~rogaway/classes/188/materials/postman.pdf)

* SET UP:
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1Mc9GlEghS1H_jiLes7VZC5p0eyTzjIEMtvOiDvSdD2o/edit). Our weekly worksheet becomes the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2019-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - *Watch before homework:* [Videos 1 - 7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) | *Watch after homework:* [Videos 2.1 - 2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) 
      - If YouTube bothers you, ask Daniel Shiffman for a link to videos on Google Drive.
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK QUESTIONS: Contribute at least 1 question below.

### Questions | [Examples](Example-Questions)
* How do I create gradient color?, Xinyue Qian
* How can I figure out the exact coordinate of the points on my sketch?, Xinyue Qian
* When a line starts from an object without outlines, how to avoid overlapping between the two?, Song
* Is it possible to adjust thickness of the letter? stroke() didn't work, Kevin
* How can I feather an object to fade out?, Nicole Ginelli

### Add Your Homework
* Chun Song -- [week01!!!](https://www.chunsongdesign.com/week01icm), [sea & bird](https://editor.p5js.org/boosong/sketches/gQkASW3Sh) 
* Kevin Lee -- [Week01](https://www.wawastudio.design/computational-media), [LOGO](https://editor.p5js.org/kevinhb92/sketches/HrFCD5K9-) 
* Sohaila Mosbeh -- [Hello There!](https://www.sohailamosbeh.com/blog/categories/commedia), [Trying To Save The World](https://editor.p5js.org/soh-bot/sketches/IgKSq1z2C) 
* Xinyue Qian -- [Week 1](https://xinyueq.wordpress.com/portfolio/week-1-how-computation-apply-to-my-interests/), [Kent's Emoji](https://editor.p5js.org/monniqian/sketches/aNftaivSO) 
* Leo Ouyang -- [Week 1 – Drawing](https://leoouyang.com/itp/icm/week1), [Gumball Watterson](https://editor.p5js.org/leoyouyang/sketches/JEMjgqYhS)
* Hanyi Zhang -- [[Blog](https://www.hanyizhang.com/itp-blog), [smile](https://editor.p5js.org/Hanyi/sketches/oxX73ugsL)]-- any other comment
* Nicole Ginelli -- [Week 0101](https://www.notion.so/nicoleginelli/Class-1-a26a3b80190d45f28baf36bd5401722d), [selfie!](https://editor.p5js.org/nginelli/sketches/9FR2hlM03)
* Caren Ye -- [So, it all starts now](https://www.carenwenqingye.com/post/so-it-all-starts-now), [some creature](https://editor.p5js.org/caren.y/sketches/NKdqPbGVu) -- any other comments
* Xiaoyun Liu -- [First Week](https://sherryliulxy.wixsite.com/itp2019/1st-blodg), [Cup or Bowl?](https://editor.p5js.org/sherryliulxy/sketches/0a3TTxHqS) -- any other comments
* Fanyi Pan -- [Week1](https://fanyipan.wordpress.com/2019/09/11/week-1-blog-post/), [Russian Dancing](https://editor.p5js.org/pan-code/sketches/9JnzvxXGN) -- any other comments
* Hyunseo Lee -- [Week01](https://hyunseo100.wordpress.com/2019/09/11/week01-icm/), [self-portrait](https://editor.p5js.org/hyunseo100/sketches/Fdw0f6SOj) -- any other comments
* Ruiqi Wang -- [week 01](https://www.ruiqi.work/itp), [shapes](https://editor.p5js.org/rw1693/sketches/MFSYxkl4r) 

***

## Week 4
* RESOURCES FROM CLASS:
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1FtIme6gx9eLAwxbCH-gYcQISlvz5MzASGRD1UKeMBR0/edit)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10
   * Maybe look at DOM Stuff
## Video Tutorials
* [Code for videos below](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/08)

### Basics
* [8.1: What is HTML? - video tutorial](https://youtu.be/URSH0QpxKo8?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.2: Creating HTML Elements with JavaScript - video tutorial](https://youtu.be/lAtoaRz78I4?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.4: Handling DOM Events with Callbacks - video tutorial](https://youtu.be/NcCEzzd9BGE?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.5: Interacting with the DOM using Sliders, Buttons and Text Inputs - video tutorial](https://youtu.be/587qclhguQg?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.7: The Basics of CSS - video tutorial](https://youtu.be/zGL8q8iQSQw?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)

## Reference Pages
* [p5 DOM library reference](https://p5js.org/reference/#/libraries/p5.dom)
* [CSS Reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)

## Getting Started with p5.js book
*  Chapters 13.4 - 13.6 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) - [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

## More Written Tutorials
* [Tutorial: Beyond the Canvas, using p5.dom](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)
* [Tutorial: Intro to HTML/CSS basics](https://github.com/ITPNYU/ICM-2018/wiki/Intro-to-HTML-and-CSS)
* [Mozilla: Introduction to HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started)
* [Mozilla: CSS Basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/CSS_basics)

### Going Further: Tutorials by Topic
#### HTML
* [8.1: What is HTML? - video tutorial](https://youtu.be/URSH0QpxKo8?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.2: Creating HTML Elements with JavaScript - video tutorial](https://youtu.be/lAtoaRz78I4?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.3: Manipulating DOM Elements with html() and position() - video tutorial](https://youtu.be/YfaJ20vXcK8?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)

#### Callbacks
* [8.4: Handling DOM Events with Callbacks - video tutorial](https://youtu.be/NcCEzzd9BGE?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.5: Interacting with the DOM using Sliders, Buttons and Text Inputs - video tutorial](https://youtu.be/587qclhguQg?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.6: Other Events and Inputs - video tutorial](https://youtu.be/HsDVz2_Qgow?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.11: Callbacks on Multiple DOM Elements - video tutorial](https://youtu.be/KeZBpeH59Q4?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.12: parent() and child() - video tutorial](https://youtu.be/eoXLD0Aw1YI?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.15: Drag and Drop a File - video tutorial](https://youtu.be/o4UmGrPst_c?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.16: Slider Dance - video tutorial](https://youtu.be/CMsD3IigG7g?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)

#### CSS
* [8.7: The Basics of CSS - video tutorial](https://youtu.be/zGL8q8iQSQw?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.8: Events "changed" and "input" - video tutorial](https://youtu.be/ZEy0_NLhdSE?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.9: CSS Selectors - video tutorial](https://youtu.be/sVo8Dbii8OQ?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.10: select() and selectAll() with CSS Selectors - video tutorial](https://youtu.be/sSQPLIHIzmg?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.13: Assigning a CSS Class Dynamically - video tutorials](https://youtu.be/KMRgLi2TBhQ?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [8.14: parent() and child() again with variables - video tutorial](https://youtu.be/4OAG_BkQcPE?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* [p5.js Sketch as Background - video tutorial](https://youtu.be/OIfEHD3KqCg?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)



* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

#### Questions ([example questions](Example-Questions))
   * Your questions here.
 
#### Homework Links
   * Nicole Ginelli -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Monni Qian -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Sohaila Mosbeh -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Caren Ye -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Boo Song --[Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Kevin Lee -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Leo Ouyang -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Hyunseo Lee -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Hanyi Zhang -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Fanyi Pan -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Sherry Liu -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)
   * Ruiqi Wang -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch)