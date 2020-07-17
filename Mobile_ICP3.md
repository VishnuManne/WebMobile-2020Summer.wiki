# Mobile_Lesson3: Developing earthquake information application for android

## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## Lesson Overview:
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

## Programming Elements:
RESTful Services, List View,Adapter,Recycling, Multi-Threading and Async Task.

## In Class Programming(ICP):

## Earthquake Info App: 
Create a mobile application with the following requirements.
1. The main activity should be a list of earthquakes.

2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

3. Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.

### Source Code:

* In this ICP we were asked to create an android application which should display a list of information regarding earthquakes and if we click on any of the item in the list it should redirect to USGS website where we can find more information about that particular earthquake in the list.

* The Earthquake.java file contains the information related to a single earthquake like: magnitude, location, time in milliseconds and url.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/2.PNG)

* Then, in QueryUtils.java file i have performed three Todo operations: First i have created a URL from requestURL string and made a GET request to it. url = new URL(requestUrl);

* Then i have performed read operation from the Url connection and stored the JSON response as a string and then i have parsed this JSON response string into JSON object to obtain values earthquake parameters like: magnitude, Place, time and Url.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/12.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/13.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/14.PNG)

* In Earthquake_Activity.java file i have performed the Fourth Todo operation by creating an intent to view the earthquake Uri. Then i have sent the created intent to launch a new activity.

* **Intent eqIntent = new Intent(Intent.ACTION_VIEW, earthquakeUri);**
* **startActivity(eqIntent);** 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/5.PNG)

* Then in the AndroidManifest.xml file i have added the internet permission which is the fifth Todo operation in the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/29.PNG)

* EarthquakeAdapter.jave file is used to create an list item layout for each earthquake and created list item layouts will be provided to an adapter to display to the user. 
 
![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/6.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/8.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/9.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/10.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/11.PNG)

* The below are the Xml files corresponding to java files in the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/16.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/17.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/18.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/19.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/20.PNG)

* Then i have set the colors for the magnitude based on the severity of the earthquake in Colors.xml file. 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/21.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/22.PNG)

* Then i have changed the app name for the application in the Strings.xml file.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/23.PNG)

* When we create a Android application the text in the header field will be on the left side by default. In order to align the text in center i have created action_bar.xml file and change the background color of header in styles.xml file.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/15.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/24.PNG)

### Outputs: 

* The below are the output screenshots of the application showing the list of all the earthquakes that are reported recently.
 
![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/25.PNG)

* We can click on any of the item in above screenshot then it will be redirected to the below screenshot page providing more information about that particular earthquake item.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/26.PNG)

* The USGS contains interactive maps when we click on them it will provide us with the co-ordinates of earthquake location.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/27.PNG)

* Finally, i will set a relevant icon to the application by using Image asset in the res folder.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP3/Documentation/28.png)