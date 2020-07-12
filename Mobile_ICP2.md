# Mobile_Lesson2: Creating an Application for Pizza Order 

## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## In Class Programming:

My Pizza: Pizza ordering app

1.Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements.

a.The main activity should look as below (make suitable changes for pizza ordering app!).

b.Add two more options for the toppings.

c.Create the 'ORDER' and 'SUMMARY' buttons beside to each other.

d.When clicked on 'SUMMARY' button, the summary should display in a new activity in a List Viewe.When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen

e.When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

### Source Code:

* In this ICP we were asked to create an application to order pizza where the application should contain two buttons 'order' and 'summary'. When we click on order button an Email should be sent to the customer will all the customer preferences and when we click on summary button it should redirect to another screen that contains customer's preferences in List view and a 'GO to order' button'.when we click on go to order button it should again redirect to main page of the application.

* First i have created 3 Empty Activities and each activity consist of files with extensions .java and .xml

* One of the empty activity created is used for Welcome page(Homepage.java,home_page.xml), order page(orderpage.java.order_page.xml) and the other one is used for Summary page(summary.java, activity_summary.xml).

* In all the xml files : i have performed drag and drop of the required fields(example: customer name,buttons,checkbox,radiobuttons) into the layout that are to be displayed on the Mobile Application into the layout and constrained them so that all the fields are properly aligned on the application.

* The below is the welcome page code for the application which consist of a button called 'order now'. when we click on that button it will redirect to another page that contains the pizza menu.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/2.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/3.PNG)

* The below is the pizza menu code which is present in orderpage.java. First i have created some variables to be used in the application and then i have checked whether the customer name field is empty or not. If it is empty and when the customer clicks on 'order' or 'summary' buttons then a text message will be displayed asking to fill the customer name field.

* Then i have calculated the price for the pizza based on the toppings selected by the customer and displayed all the details in an email which can be sent to the customer when the order button is clicked on the Pizza menu page. I have used an implicit intent for the Email functionality when clicked on order button.

* I have also added the quantity option to increase or decrease the number of pizza's and the size of the pizza(small,medium and large).

* When the user clicks on summary button it will provide all the customer preferences for making the pizza in a fresh page of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/5.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/6.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/8.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/9.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/10.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/11.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/12.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/13.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/14.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/15.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/16.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/17.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/18.PNG)

* When the summary button in the orderpage.java is clicked then it will be redirected to the below code(summary.java). 

* It will display the customer preferences and a button 'go to order' button. When we press on go to order button it will again redirect to the main page(orderpage.java). 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/19.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/20.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/21.PNG)

* The below is the strings.xml which contains the text to be displayed as content in the Email

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/22.PNG)

* The below is the Manifest.xml file which contains the app label.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/23.PNG)

* The below is the code to create increase and decrease buttons and add styling to them.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/24.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/25.PNG)

### Outputs:

* The below are the output screenshots for the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/26.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/27.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/28.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/29.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/30.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/31.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP2/Documentation/32.PNG)
