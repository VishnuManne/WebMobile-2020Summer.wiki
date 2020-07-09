# Mobile_Lesson1: Developing simple login applications for Android

## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## Lesson Overview:
Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will learn how to create, build, run and debug a program in AndroidStudio

## Use Case Description:
Hello World program for AndroidOS

## Programming Elements:
Basics of Android (Activity)

## In Class Programming:

### Simple Login:
Create a basic login application

Understand the starter code given for text view, button view and make a simple login applicationwith the following requirements. 

a. The main activity should look as below (make suitable changes tothe login app!). 

b. Create the 'LOGIN' buttonin login screen

c. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user

d. Create the 'LOGOUT' buttonin welcome screen

e. When clicked on 'LOGOUT' button, the screen should navigate to login screen 

### Source Code:

* In this ICP we were asked to create an Android application for Login page using Android Studio where the user need to enter the username and password and, when he clicks on the login button the application should redirect to a welcome screen.

* First i have installed the JDK(Java development Kit) and AndroidStudio, then i have turned on the developer options on my Android device and enabled the USB debugging.

* Then i have downloaded the USB drivers for Android device and updated the drivers in the PC.

* Then i have created 2 Empty Activities and each activity consist of files with extensions .java and .xml

* One of the empty activity created is used for Login page(MainActivity.java,activity_main.xml) and the other one is used for welcome screen(HomePage.java, activity_home_page.xml).

* In both the xml files : activity_main.xml, activity_home_page.xml i have performed drag and drop of the required fields(example: username,password,login,logout) into the layout that are to be displayed on the Mobile Application into the layout and constrained them so that all the fields are properly aligned on the application.

* Then in the MainActivity.java file i have initialized some variables and declared them as private and these variables are assigned with the values from id's in the activity_main.xml file

* I have defined username and password variables with static values and if the credentials entered using the mobile application didn't match with this static values then a text "Invalid Credentials" is displayed on the screen. To limit the number of attempts to login i have initialized a counter which will be decremented each time when the user enters invalid credentials. 

* I have initialized a flag which toggles when valid credentials are entered through the login screen and when the flag toggles the welcome page can be seen.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/2.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/5.PNG)

* In HomePage.java file logout button is referred from the XML file and redirects to the login screen when clicked on it.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/6.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/8.PNG)

* Then i have added internet permission in AndroidManifest.xml file to enable internet access in device/emulator.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/112.PNG)

* When we create a Android application the text in the header field we on the left side by default. In order to align the text in center i have created action_bar.xml and dashboard.xml files and change the background color of header in styles.xml file.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/9.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/10.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/11.PNG)

### Outputs:

* I have created a virtual device using AVD Manager and then i have ran the application and below are the screenshots of the virtual device showing the functionality of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/12.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/13.png)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/14.PNG)

* I have also tested the application on Android device and below is the screenshot of the application.

* The Application is working perfectly on both emulator and the physical Android device.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP1/Documentation/111.jpeg)


