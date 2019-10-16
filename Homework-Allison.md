## Guidelines

A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).


## E-mail Allison

    aparrish@nyu.edu

## Allison's in-class examples

I save all of my in-class p5js examples in the web editor. [You can see a full list here](https://alpha.editor.p5js.org/allison.parrish/sketches).

## How to turn in your homework assignments

Assignments are due *before class begins* each week. I will not give credit for assignments that are turned in late. Keeping in mind that I want you to succeed, and that the material can sometimes be challenging, I *infinitely* prefer inchoate or tentative work to work that is turned in late.

[Use this form](https://forms.gle/tB1mFyXAdouAwx7f8) to turn in your homework assignments.

## Scratch document for in-class collaboration

[This is a scratch document for in-class collaboration](https://docs.google.com/document/d/1WyaXei6NnpefHwBwBytSjxya0mLHvBx6aoJXX62s7bE/edit?usp=sharing), like sharing links to our sketches, asking questions, etc. I might ask you to add a link to your web editor sketch when we do in-class workshops and exercises.

## Week 1: Introduction and drawing

Make sure to set up the following:

* Sign up for [a p5.js web editor account](http://editor.p5js.org)
* Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)

Allison's notes:

* [JavaScript in the console](http://creative-coding.decontextualize.com/browser-console/)
* [First steps](http://creative-coding.decontextualize.com/first-steps/)

### Assignment

* Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Elegant Composition](https://alpha.editor.p5js.org/projects/SyzYISCi)
* Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2016/wiki/Inspiration). In the same post (or a new one), document the process of creating your sketches.  What pitfalls did you run into?  What could you not figure out how to do?  How was the experience of using the web 
editor?  Did you post any issues to github?

### Resources

* [Week 1 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/01_intro.md)

### Read and watch for next week

Videos listed in [Week 2 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/02_animation.md).

## Week 2: Animation, variables

Allison's notes and examples:

* [Expressions, variables and loops](https://creative-coding.decontextualize.com/expressions-variables-and-loops/)
* [Interaction](https://creative-coding.decontextualize.com/interaction/) (for `mouseX` and `mouseY`)
* [Changes over time](https://creative-coding.decontextualize.com/changes-over-time/) (for "Changing variables over time")
* [Sines, cosines, radians, the unit circle](https://editor.p5js.org/allison.parrish/sketches/h6JW7hIS-)

### Assignment

Create a sketch that includes (all of these):

* One element controlled by the mouse.
* One element that changes over time, independently of the mouse.
* One element that is different every time you run the sketch.

You can choose to build off of your week 1 design, but I might suggest starting over and working with one or two simple shapes in order to emphasize practicing with variables.  See if you can eliminate all (or as much as you can) hard-coded numbers from the sketch.

### Read and watch for next week

Videos listed in the [Week 3 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/03_interaction.md).

Example code:

* Video Examples: [3.1-4.2](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* Getting Started with p5 Examples: [04, 05, 06, 08](https://github.com/lmccart/gswp5.js-code).
* Learning Processing Examples: [chp03-06](https://github.com/shiffman/LearningProcessing-p5.js)
* [Animation examples from ICM 2015](https://github.com/ITPNYU/ICM-2015/tree/master/02_animation)

## Week 3: Conditionals

Allison's notes:

* [Expressions, variables and
  loops](http://creative-coding.decontextualize.com/expressions-variables-and-loops/)
* [Interaction](http://creative-coding.decontextualize.com/interaction/)
  (scroll down for relational expressions and conditionals)

### Assignment

For this assignment, you'll be working in pairs. Make a rule-based animation that incorporates motion and interaction and includes a user interface element of your own design. Things to try:

* Make a rollover, a button, or a slider from scratch. Compare your code to
  the examples in "Examples" below. Later we'll look at how this compare to
  interface elements we'll get for free from the browser.
* Create an algorithmic design with simple parameters. Make your
  interface element control the appearance or behavior of the algorithmic
  design.
* When working in teams, try working separately and then combining your work
  together. Overlay your sketches, or have the interface element you created
  control your partner's algorithmic design (and vice versa). Trade sketches
  and riff on your partner's work. Or, sit next to each other at one keyboard
  and take turns coding while looking over each other's shoulder.

### Read and watch for next week

Videos listed in the [Week 4 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/04_loops.md).

## Week 4: Repetition with loops

Allison's notes:

* [Expressions, variables and
  loops](http://creative-coding.decontextualize.com/expressions-variables-and-loops/)

### Assignment

Create an interactive artwork that implements the concept of repetition with variation. Use at least one for loop. (Note that this assignment might be easier if you consider making it non-interactive—try putting `noLoop();` in your `setup()` function.)

### Inspiration

* [10 PRINT](https://www.youtube.com/watch?v=m9joBLOZVEo) ([Shiffman's sample
  implementations in
  p5.js](https://gist.github.com/shiffman/e683b93f5600dbb7495f)); ([video by
  Casey Reas](http://reas.com/yesno_s2/))
* [Casey Reas Process 6](http://reas.com/p6_images1_p/)
* [Gerhard Richter Color
  Charts](https://www.gerhard-richter.com/en/art/paintings/abstracts/colour-charts-12)
* [Taroko Gorge by Nick Montfort](http://nickm.com/taroko_gorge/)
* [Repetition with variation mood
 board](https://www.google.com/search?q=repetition+with+variation&safe=off&source=lnms&tbm=isch).
* [Vera Molnar](https://web.archive.org/web/20190829030707/http://www.seniorandshopmaker.com/exhibitions/2015/3/18/vera-molnar-regarding-the-infinite)

### Read and watch for next week

Videos listed in the [Week 5 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/05_functions.md) with links to tutorials, videos and examples.

## Week 5: Functions

Allison's notes:

* [Transformations and functions](http://creative-coding.decontextualize.com/transformations-and-functions/)
* [Functions](http://creative-coding.decontextualize.com/functions-continued/)

### Assignment

Re-work an existing assignment, using functions to compartmentalize your code. Write at least one function that takes parameters and one function that has a return value. If your existing assignments already make use of functions, or if you don't want to build on existing work, feel free to make a new experiment from scratch. Goals and things to try:

* Break code out of `setup()` and `draw()` into functions.
* Use a function to draw a complex design ([like this](https://alpha.editor.p5js.org/projects/rylf4S5K6)) multiple times with different arguments.
* Write a function to that returns the result of a mathematical operation that you need to do several times in your code.  
* Reorganize "groups of variables" into objects.
* If you are feeling ambitious, try embedding a function into an object.

### Read and watch for next week

Videos listed in the [Week 6 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md).

Examples:

* [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
* [Video Examples for Objects and Arrays](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
* [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

## Week 6: Objects and arrays

Allison's notes:

* [Arrays and objects](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Objects with methods](http://creative-coding.decontextualize.com/objects-with-methods/)
* [Classes as object factories](https://creative-coding.decontextualize.com/object-factories/)

### Assignment

Arrays and objects allow you to do something new with your programs: keep track
of user action over the course of your sketch's execution. For this week's
assignment, create a sketch that takes advantage of your new skills. The sketch
should allow the user to use clicks, key presses, etc. to add new elements to
the scene (and potentially to remove them later). Your sketch should use an
*array of objects*. (Using a constructor function or the `class` syntax is optional.)

### Read and watch for next week

Videos listed in the [Week 7 curriculum outline](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/07_dom.md).

* p5.dom section of Chapter 13 in Getting Started with P5.js
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

## Week 7: Document object model (DOM), final projects

Allison's notes:

* [Browser controls](http://creative-coding.decontextualize.com/browser-controls/)
* [The Elements of HTML](http://hypertext.decontextualize.com/elementary/)
* [CSS with Style](http://hypertext.decontextualize.com/css-with-style/)
* [Your position is clear](http://hypertext.decontextualize.com/your-position-is-clear/)

See also:

* [Tutorial: Intro to HTML and CSS](https://github.com/processing/p5.js/wiki/Intro-to-HTML-and-CSS)
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)
* [p5.js DOM library videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* Chapter 13 in Getting Started with P5.js
* [p5.js dom reference](http://p5js.org/reference/#/libraries/p5.dom)
* [CSS reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)
* [Learn Layout](http://learnlayout.com/): a great guide to writing CSS

### Read and watch for next week

* [Curriculum for ICM: Media Week 1](https://github.com/ITPNYU/ICM-2019-Media/blob/master/weeks/01_pixels.md)

## Final Project Documentation

It's up to you to figure out how to best document your project, here are some guidelines if you aren't sure what to include.

* Title
* Brief written description
* Visual Documentation: sketch running online, images, video, etc.
* References: links to related projects, code samples, etc.
* Source code (please cite your sources in the code comments)

