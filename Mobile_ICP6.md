# Mobile_Lesson6: Speech to Text and Text to Speech

## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## Lesson Overview:
In this lesson, we are going to discussspeech to text and text to speech applications.

## Programming Elements:
Speech to Text and Text to Speech

## In Class Programming(ICP):

Create a Medical AssistantApplication in the following steps.

### Source Code:

The below is the source code for the application where i have used the source code of speech to text use case and made the required changes to complete the application.It contains all the the functionalities. The onInIt function displays hello, whenever the app is loaded, whereas the startvoiceinput displays the google Speech-to-text prompt and starts recognizing the voice, and the last function is to display the text on the screen.

* In the below AndroidManifest.xml file i have added the permission to record the audio which is used for the microphone.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/1.PNG)

* This is the MainActivity.java file where i have made the changes to complete the requirements.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/2.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/5.PNG)

* Th below is the XML file corresponding to the MainActivity.java file where i have aligned all the buttons properly which are to be displayed on the frond end of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/6.PNG)

* The below is the action_bar.xml file which i have used to adjust the text to center in the header of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/7.PNG)

* As soon as the app opens,it should say hello

We were asked to display a message(Hello) from the assistant as soon as we open the application.The corresponding code is added the MainActivity.java file.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/9.jpg)

* Then the user clicks on the mic button to say hello. Once the user said hello, the app should speak, "what is your name?"

Once we receive a message from the assistant(application) we need to reply back with an hello by clicking on the mic button. Then the assistant will ask for our user name.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/10.jpg)

* Then the user clicks on the mic button to say, "My name is" +<your name>. Also, show the name on the screen 

When the assistant asks for the user name the user need to reply back with his name by using the mic button. And also the name of the user is extracted from the user's reply and saved it as editor level. And the user name is displayed on the screen

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/11.jpg)

* When the user asks the following questions, appropriate answers should be given:

We were asked to implement any three of the below operations. I have implemented all of them.

**Question:** I am not feeling good. What should I do?

**Answer:** I can understand. Please tell your symptoms in short.

When the user says I'm not feeling good then the assistant will reply back with a message as :I can understand. Please tell your symptoms in short.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/12.jpg)

**Question:** Thank you, my Medical Assistant

**Answer:** Thank you too + <user name>+ Take care

When the user says Thank you then the assistant will reply back with thank you too along with our name as shown below.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/15.jpg)

**Question:** What time is it?

**Answer:** The time is +<current time>

When the users asks what time is it then the assistant will reply back with the current time.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/14.jpg)

**Question:** What medicines should I take?

**Answer:** I think you have a fever. Please take this medicine.

When the user asks what medicines should i take then the assistant will reply back as: I think you have a fever. Please take this medicine.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/13.jpg)

I have also added an Icon to the application as shown below:

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP6/Documentation/8.png)