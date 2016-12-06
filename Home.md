# Multimedia Programming I
## MMP 210 Fall 2016

###General 
* Section 1400
* Time: Tuesday 2pm - 5:40pm
* Classroom: Fiterman 706

Professor Kyle Greenberg

Email: kyle dot greenberg at nyu dot edu

Office S622C


Office Hours
Tuesdays 1pm-2pm ||
Thursdays 4pm-5pm

Course site: http://github.com/kgrnbrg/mmp210/
Notes: http://kgrnbrg.github.io/mmp210/
Examples (1400): 

###Course Description

This course introduces the basic concepts of programming for multimedia. Students will learn the principles of object oriented programming and how to create scripts for the manipulation of video, graphics, and text to construct a complete multimedia presentation.

(Basic Skills: ENG 088 or ESL 062, ACR 094; Prerequisite: MMP100; Co-requisite: MAT 051)

###Attendance

At BMCC, the maximum number of absences is limited to one more hour than the number of hours a class meets in one week. For example, you may be enrolled in a four-hour class. In that class, you would be allowed 5 hours of absence (not 5 days). In the case of excessive absences, the instructor has the option to lower the grade or assign an F or WU grade.

###Course Requirements

Grading is based on successful completion of all assignments, class participation and attendance. Assignments must be handed in on time. Points will be deducted for work that is handed in late. Assignments may not be accepted for grading if they are late.

* Teacher evaluation: 10%
  * Attendance and participation in the course. Students are expected to take part in in-class exercises, lectures, and peer feedback.
* Assignments: 30%
  * Aggregate of in class and homework assignments.
* Midterm: 25%
 * Midterm will be presented in Week 8.
* Final: 35%
 * Final project will be developed over last 3-4 weeks of semester and due on the last day of class.
* Assignments will be posted on GitHub with URLs submitted via Blackboard. Grades and comments will be posted on Blackboard. 20% credit will be taken off any assignments handed in late.

###Software

* Text Editors: Brackets
* Browser: Chrome
* GitHub
* [P5] (https://p5js.org/download/)

###Textbook 
There is no official textbook for this class. Students interested in text book resources may explore these options:

* [JavaScript: The Definitive Guide](http://shop.oreilly.com/product/9780596000486.do)
* [Eloquent JavaScript](http://eloquentjavascript.net/contents.html), Marijn Haverbeke
* [Beginning JavaScript](http://www.amazon.com/Beginning-JavaScript-Paul-Wilton/dp/0470525932), Paul Wilton and Jeremy McPeak
* [JavaScript & jQuery](http://javascriptbook.com/)

###Computer Labs

Computers are available for student usage in the locations listed on http://www.bmcc.cuny.edu/it

###Tutoring

For MMP and MMA tutoring, please visit BMCC's tutoring schedule.

###Topics

* Programming Basics
* Statements
* Control Structures
* expressions
* functions
* methods
* objects
* variables
* JavaScript syntax and best practices
* Document Object Model (DOM)
* Object oriented coding
* Interactivity with events, keyboard and mouse input
* APIs
* HTML5
* Canvas and graphics
* Multimedia elements
* Web Applications

##Schedule

###Week 1: Intro to JavaScript, p5.js
<b> In-Class </b>

* HTML5
* HTML/CSS/JavaScript
* p5.js
* Cartesian coordinates and screen coordinates

<b>Homework</b>

* Send me an email (kyle.greenberg@nyu.edu) so I can invite you to the [slack channel](mmp2f2016.slack.com)
* Create a website that is a self portrait, as well as space that you can use as a portfolio. It should include: 
   *  Image
   *  Stylesheet
   *  Text
   *  Bonus points Menu & p5
* Watch these Daniel Shiffman Coding Rainbow
   * [What is HTML?](https://youtu.be/URSH0QpxKo8)
   * [Creating HTML Elements with Javascript](https://youtu.be/lAtoaRz78I4)
   * [What is p5](https://youtu.be/8j0UDiN7my4)
   * [Basics of Drawing](https://youtu.be/D1ELEeIs0j8)

* For Reference [W3 School](http://www.w3schools.com/html/html_basic.asp), [HTML breakdown](https://owenroberts.github.io/mmp210/week1/index.html), [P5 breakdown](https://owenroberts.github.io/mmp210/week1/p5.html)

###Week 2: Statements, variables, operators

* JavaScript statements, variables and operators
* p5 color, stroke and fill

<b>Homework</b>
Assignment 2

* Read from Javascript & JQuery Chapter 2 (Basic Javascript Instructions

* Watch Shiffman on [Color](https://www.youtube.com/watch?v=9mucjcrhFcM&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=3)

* Code Part 1
   * Using p5, create a design that uses variables as the arguments for the drawing functions.
     *  Drawing functions include fill(), stroke(), rect(), line(), ellipse(), triangle() etc...
          * fill(0); // NOT VALID
          * var c = color(255,0,255);
          * fill ( c ); // VALID
   * There should be at least 5 colors and 5 shapes

* Code Part 2
 * Using JavaScript, make an HTML page with 
     *  at least 2 variables
     * 1 arithmetic operator 
     * 1 string concatenation



<b>Other</b>

Feeling iffy about your HTML + CSS? 

* [Do this lesson](https://www.codecademy.com/courses/web-beginner-en-HZA3b/0/1?curriculum_id=50579fb998b470000202dc8b)

* [Get the ball rollin on Javascript] (https://www.codecademy.com/courses/getting-started-v2/0/1)
  
###Week 3: Logic

To make your life easier we are going to start using this [p5 web editor](https://alpha.editor.p5js.org/)
Create an account and save your code examples and homework there.

####In Class

* [JavaScript comparison operators and conditionals](https://owenroberts.github.io/mmp210/week3/index.html)
* [p5 system variables](https://owenroberts.github.io/mmp210/week3/p5.html)
* [Color and Shapes Quiz!](https://itpnyu.github.io/ICM-Quizzes/week1-drawing/)

####Homework

* Create a design that uses system variables to change the color or size of the shapes being drawn
* The color should change over time or space
* Time can be measured with [frameCount](https://p5js.org/reference/#/p5/frameCount)
* Space is measured with [mouseX](https://p5js.org/reference/#/p5/mouseX), [mouseY](https://p5js.org/reference/#/p5/mouseY), width and height.
* Shiffman 
 * [Variables/MouseX&Y](https://www.youtube.com/watch?v=RnS0YNuLfQQ&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=5)
 * [Make Variables](https://www.youtube.com/watch?v=Bn_B3T_Vbxs&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=6)
 * [Objects](https://www.youtube.com/watch?v=-e5h4IGKZRY&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=7)
 * [Random](https://www.youtube.com/watch?v=nfmV2kuQKwA&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=9)
 * [Map](https://www.youtube.com/watch?v=nicMAoW6u1g&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=8)


####For your consideration
[Rune Madsen - Programming Design Systems](https://programmingdesignsystems.com/shape/basic-shapes/)

[Geometric Abstraction](https://www.google.com/culturalinstitute/beta/u/0/entity/%2Fm%2F05bw0l)

[Interaction of Color](https://www.amazon.com/Interaction-Color-50th-Anniversary-Edition/dp/0300179359/ref=pd_sim_14_2?ie=UTF8&dpID=41wes0uTbYL&dpSrc=sims&preST=_AC_UL160_SR101%2C160_&refRID=072WSN6TN47ES08WK48V)

[Getting Started with p5.js: Making Interactive Graphics in JavaScript and Processing](Getting Started with p5.js: Making Interactive Graphics in JavaScript and Processing)

[Long Live the Web](http://jblomo.github.io/webarch253/slides/Long_Live_the_Web.pdf)

###Week 4: Loops

#####Review Quizzes
* [Variables Quiz](https://docs.google.com/document/d/1Fs4Qyw1nEODZNFG3pJhh05KMQ-U3WCUjVPhPz5bZIk0/edit?usp=sharing)
* [Condtionals Quiz](https://docs.google.com/document/d/1pOLkbRqh6A_7-v5zd2R2KpjwvRdFYL2XyPcqvg4w7BA/edit?usp=sharing)

#####Slides

* [JavaScript for loops](https://owenroberts.github.io/mmp210/week4/index.html)
* [p5: drawing with loops](owenroberts.github.io/mmp210/week4/p5.html)
* [CodeAcademy For Loops](https://www.codecademy.com/courses/javascript-beginner-en-NhsaT/0/1)

#####Homework

* Draw the a grid of windows like the front of a city building.
  * Each window should be at least 5 shapes.
  * Use your apartment building or [Windows of New York ](http://windowsofnewyork.com/)for inspiration.
* Watch these videos
  * [while and for video tutorial](https://www.youtube.com/watch?v=cnRD9o6odjk&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=14)
  * [nested loops video tutorial](https://www.youtube.com/watch?v=1c1_TMdf8b8&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=15)


###Week 5: Functions
**Class Slides**

* [JavaScript functions](https://owenroberts.github.io/mmp210/week5/)
* [p5: defining functions](https://owenroberts.github.io/mmp210/week5/p5.html)

**In-Class Quiz**

*	[Conditionals and Loops Review](https://itpnyu.github.io/ICM-Quizzes/week3-conditionals-loops/)

**Homework**

* Rewrite your window drawing as a defined function.
* Use it to draw at least two windows with different origin and size.
* Upload to your server and submit URL via Blackboard.
* Watch Shiffman
	* [Functions Inside of Objects](https://www.youtube.com/watch?v=QoFWCPVpWUE&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=19)
	* [Function Basics](https://www.youtube.com/watch?v=wRHAitGzBrg&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=16)
	* [Function Parameters and Arguments](https://www.youtube.com/watch?v=zkc417YapfE&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=17)
	* [Functions and Returns](https://www.youtube.com/watch?v=qRnUBiTJ66Y&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=18)

**More Review**

* [CodeAcademy: Function](https://www.codecademy.com/courses/functions-in-javascript-2-0/0/1)

**For your consideration**

* [The Work of Art in the Age of
Mechanical Reproduction ](http://www.berk-edu.com/VisualStudies/readingList/06b_benjamin-work%20of%20art%20in%20the%20age%20of%20mechanical%20reproduction.pdf)

###Week 6: Animation
**Class Slides**

* [p5: animation, random, modulo](https://owenroberts.github.io/mmp210/week6/)

**Examples**

* [Draw a spaceship](http://alpha.editor.p5js.org/projects/Bk6i8q00)
* [Animation](http://alpha.editor.p5js.org/projects/rkHgDcAR)

**In-Class Quiz**
 
* [Functions Quiz](https://itpnyu.github.io/ICM-Quizzes/week4-functions/)

**Homework**

* Write a spaceship function (if you don't like spaceships, make a car, or a animal, or anything else that moves)
* Animate the spaceship in space and color
* Message Kyle on Slack the topic you will be focusing on for the midterm 

**Midterm**

* [Midterm assignment](https://docs.google.com/document/d/1xG13ezYEQdYGaoLMNlS7onHIkPfWiq-KcZ1fMjkf02I/edit?usp=sharing)

###Week 7: Text

**Class Slides**

* [p5: text](https://owenroberts.github.io/mmp210/week7/index.html)
* [p5: push, pop, transform](https://owenroberts.github.io/mmp210/week7/transform.html)
* [Thea] Hosting your work online 

**Homework**

* Work on your midterms!
* Make an animated logo with your name 
  * Should use text and other shapes
* Send progress report on midterm to Kyle

###Week 8: Generating designs  

* [p5: Generating patterns](https://owenroberts.github.io/mmp210/week8/)
* [Thea] Embedding P5 into HTML
* Work on Midterms!
* Send progress report on midterm to Kyle

**For your consideration**

*  [Concept review: objects](http://coursescript.com/notes/interactivecomputing/objects/)
*  [Concept review: animation](http://coursescript.com/notes/interactivecomputing/animation/)
*  [Generative landscapes](https://generativelandscapes.wordpress.com/2014/08/15/complex-pattern-from-simple-arcs-example-3-6/)
*  [Grids: Generative pattern design](http://nicholas-taylor.com/Grids)
*  [Libs Elliott: Generated quilt design](http://themakersnation.com/maker-spotlight-libs-elliott/)

###Week 8.5 Midterm Workshop

* Work on Midterms

###Week 9: Arrays || Midterms due [November 8th]

**Class agenda**

* Present Midterms
  * Every student will have 5 minutes to present and 2-3 minutes for feedback.
  * [Grading Rubric](https://docs.google.com/document/d/1s-KK1thZbA2bHde_S-hDn1DQXnL0MIzVgbIcvCVPEgc/edit?usp=sharing)	

* [Arrays](https://owenroberts.github.io/mmp210/week9/)
* Examples
  * [Zoog!!!](http://alpha.editor.p5js.org/projects/Syy1qQAxl)
  * [Buttons](http://alpha.editor.p5js.org/projects/Hk2-5XRlg)
  * [So many balls](https://www.youtube.com/watch?v=VIQoUghHSxU&index=20&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
  * [Let's talk about spaceships](http://alpha.editor.p5js.org/projects/rJfbsQAxl)

**Videos**
 
 * [Shiffman talks about arrays 6.1 - 6.3](https://www.youtube.com/watch?v=EyG_2AdHlzY&index=24&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)

**Read**

 * [Data Structures: Objects and Arrays](http://eloquentjavascript.net/04_data.html#annotations:7494783)
 * [More explaination](http://javascript.info/tutorial/array)

**Homework** 

 * Final deadline to catch up on homework or you are receiving a 0 on it instead of a passing grade.
 * Write a p5 sketch that uses arrays and draws an object many many times using ARRAYS! 

###Week 10: Objects
**Slides**

* [Objects](https://owenroberts.github.io/mmp210/week10/)

**Example** 

* [Spaceship OBJ](http://alpha.editor.p5js.org/projects/HJ-9RFDZe)

**Read**

* [Code formatting](http://javascript.crockford.com/code.html)
* [Working with objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)
* [The secret life of objects](http://eloquentjavascript.net/06_object.html)

**Watch DShiff**

* [What is a Javascript object?](https://www.youtube.com/watch?v=-e5h4IGKZRY)
* [6.3-6.11 OBJECTS OBJECTS OBJECTS](https://www.youtube.com/watch?v=pGkSHeEZLMU&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=22)

**Homework**

* Draw an object of a face that reflects how you are feeling this week and use arrays to draw that face over and over again.

**Extra Credit**

* [Do this quiz](https://itpnyu.github.io/ICM-Quizzes/week5-objects-arrays/)

**Expect**

* Midterm feedback this week

###Week 11: Interaction

**Class Slides**

* [Interaction](https://owenroberts.github.io/mmp210/week11/)
* [Beyond the Canvas](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

**DShiff Videos**

* [Watch all of these videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)

**Dom Quiz**

* [Manipulating the Dom quiz](https://itpnyu.github.io/ICM-Quizzes/week7-dom/
), do you have what it takes?!

**References**

*	[CSS Reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)
*  [p5 Dom Library](http://p5js.org/reference/#/libraries/p5.dom)
*  [HTML Reference](https://github.com/processing/p5.js/wiki/Intro-to-HTML-and-CSS#css)

**Homework**

* Create a webpage that extends beyond the canvas, using p5.dom.js. Make sure it is included in your sketch or nothing will work!
* Some questions to consider
   * Do you write HTML elements into index.html?
   * Do you "generate" HTML elements with code in p5?
   * Do you write CSS styles into index.html or style.css?
   * Do you apply styles in code with the style() function?

###Week 12: Image

**Class Slides**

* [Image](https://owenroberts.github.io/mmp210/week12/)


**DShiff**

* [Videos and Pixels](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)

**THE FINAL ASSIGNMENT**

* [Final assignment](https://docs.google.com/a/nyu.edu/document/d/1kdbVd-e67oAYzdS4HB6xaMQDLrkAVLutrLdHWaCfyDA/edit?usp=sharing)

**Homework**

* Using the material from this class, what can you do with this [picture](https://slack-files.com/T25CKG61H-F37TR8AJW-86b19101af)? Or this [video](https://slack-files.com/T25CKG61H-F376YNY4Q-ba9ae2981f)?


###Week 13: Libraries

**Class Slides**

* [Are here!](https://docs.google.com/presentation/d/1wxkKHbOFE8eZVgEZBiVWdQVL4B_pQBh1hVxlwB9Lq6M/edit?usp=sharing)
* [p5.play](https://owenroberts.github.io/mmp210/week13/)

**Class Examples**

* [Weather Data](https://alpha.editor.p5js.org/kgrnbrg/sketches/SJHA437Qg)
* [Animation](https://github.com/kgrnbrg/mmp210/tree/master/Week%2013)


**References**

* [Working with Data](https://github.com/processing/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
* [Loading JSON](https://p5js.org/reference/#/p5/loadJSON)
* [APIs](https://github.com/toddmotto/public-apis)
* [p5.play lib](http://p5play.molleindustria.org/)

**Interesting Readings**

* [Jer Thorp - Art and The API](http://blog.blprnt.com/blog/blprnt/art-and-the-api)
* [A computer program used for bail and sentencing decisions was labeled biased against blacks. It's actually not that clear.](https://www.washingtonpost.com/news/monkey-cage/wp/2016/10/17/can-an-algorithm-be-racist-our-analysis-is-more-cautious-than-propublicas/?utm_term=.8cd455dd04c2)

**Homework**

* Work on your finals!!

**Shows**

* [Big Screens](https://tisch.nyu.edu/itp/events/fall-2016/big-screens-2016)
* [NIME](https://tisch.nyu.edu/itp/events/fall-2016/nime-2016)


###Week 14: Review

###Week 15: Final presentations

## Tools
* [p5.js](http://p5js.org)
* [p5.js on GitHub](https://github.com/processing/p5.js)
* [p5.js CDN](http://cdnjs.com/libraries/p5.js)
* [Node](http://nodejs.org/)
* [RitaJS](https://github.com/dhowe/RiTaJS)

## JS reference books
* [JavaScript: The Definitive Guide](http://shop.oreilly.com/product/9780596000486.do)
* [Eloquent JavaScript](http://eloquentjavascript.net/contents.html), Marijn Haverbeke
* [Beginning JavaScript](http://www.amazon.com/Beginning-JavaScript-Paul-Wilton/dp/0470525932), Paul Wilton and Jeremy McPeak
* [JavaScript & jQuery](http://javascriptbook.com/)


## Learning / Intro
* [CodeAcademy: JavaScript](http://www.codecademy.com/tracks/javascript)
* [How to learn JavaScript properly](http://javascriptissexy.com/how-to-learn-javascript-properly/)
* [JavaScript the right way](http://www.jstherightway.org/)
* [Code School](https://www.codeschool.com/paths/javascript)
* [JavaScript garden](http://bonsaiden.github.io/JavaScript-Garden/)
* [A re-introduction to JS by Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
* [JavaScript 101 from JQuery](https://learn.jquery.com/javascript-101/)
* [Dan Shiffman](https://www.youtube.com/user/shiffman/playlists)

## Tools
* Checking code: [JSLint](http://www.jslint.com/) / [JSHint](http://www.jshint.com)
* Browser debugging: Chrome Developer Tools ([tutorial](https://developer.chrome.com/extensions/tut_debugging)) / Firebug ([tutorial](http://www.developerfusion.com/article/139949/debugging-javascript-with-firebug/))
* Mobile debugging [jsconsole.com](http://jsconsole.com)
* Sharing code snippets (useful for asking questions): [gist.github.com](http://gist.github.com)

