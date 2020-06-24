# Name:
Vishnu vardhan reddy Manne
# Class ID:
22
# Student ID:
16290738

# In Class Programming (ICP):

## To-do application:

Develop a basic to-do listapplication using Angular (not AngularJS)elements which are discussed and used in Use Case

## Countdown Timer:

Develop a basic countdown timerapplication using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementingdisplay of the months, days, hours, minutes, and seconds to a user entered event.If possible, combine both the To-do and Countdown Timer in a single application.

### Source Code:

* Initially i have installed node.js and angular as mentioned then i have created a new project and created a new component 'todos' using the 'ng generator component <component name>' and added the component created to the root using the selector of the component. I have combined both the applications and built them as a single application and below is the source code for it.

* For the To-do application we need to specify the task to be accomplished and the time to be completed in and we need to save the task. Then all these saved tasks will appear in a array of tasks. We can add any number of tasks or delete them using the selective options.

* In the countdown timer task user enters a specific date and then using the date function of the javascript we calculate the difference between user specified date and today's date and split the difference between these two days into days,hours,minutes and seconds.

* The todos.html file contains the html for both the application and todos.css contains the css. todos.ts is the typescrpt file which describes the behavior of the application. It contains functions for the operations performed in the application such as: savetimer, savetodo,removetodo,toogletodocomplete,getcountdown.


![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/2.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/5.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/6.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/8.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/9.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/10.PNG)

### Output:

* The following is the front end interface for the to-do and countdown timer applications which are built together as a single application:

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Web_ICP5/Documentation/11.PNG)
