# Mobile_Lesson4: Accessing the hardware components of the Androidsystem
## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## Lesson Overview:
In this lesson, we will learn how to access the different components of the Android system such as the camera, location, and sensors. These can be incorporated in any apps to add more features in addition to apps that are built entirely on these components.

## Programming Elements:
Accessing the different hardware components of the Android system(location, camera, microphone, Accelerometer, Gyroscope)

## In Class Programming(ICP):

1.**Google Maps:**

a. Modify the LocationActivityclass to display user's current location with a marker on the map

b. Hint: Use Location service and Geocoder classes to complete the task

c. Reference: https://developers.google.com/maps/documentation/android-api/current-place-tutorial

2.Camera:Modify the CameraActivityclass to capture the image

3.Audio (microphone): Modify the AudioRecordingActivityclass to record and reply the audio

4.Storage:Modify the StorageActivityclass to store and display the stored text

### Source Code:

* In this ICP we were asked to access hardware components of the android system like Location, camera, microphone and Storage.

* The MainActivity.java file contains four buttons related to the four hardware components. If we click on any of the button then we will be redirected to the corresponding java class.
  
![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/2.PNG)

* When the user clicks on display current location then he will redirected to the below page.

* In order to obtain the user's current location we need to obtain maps and location so i have generated the Google maps API token and placed them in the strings.xml and androidmanifest.xml file. Then i have requested the ACCESS_FINE_LOCATION(permission for GPS provider) and ACCESS_COARSE_LOCATION(permission for network provider) in order to obtain the user's current location.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/4.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/5.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/6.PNG)

* When the user clicks on capture a photo then he will redirected to the below page.

* I have changed the ACTION_IMAGE_CAPTURE function so that when the user clicks on the camera button then the camera app will be opened and we can capture the image. And also the captured image is displayed below the camera button.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/8.PNG)

* When the user clicks on Record Audio button then he will redirected to the below page.

* There are four options available on the screen: start a recording,stop a recording, play a recording and stop play. 

* When the users clicks on start recording then we need to allow the microphone to record the audio by giving the permission.

* The have written the methods: startRecord(),stopRecord(),playRecord(), and stopPlay() inorder to obtain the required functionality for accessing the microphone hardware component of the android system.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/9.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/10.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/11.PNG)

* When the user clicks on Save Notes button then he will redirected to the below page.

* Here the user needs to enter the text to be stored in the empty field provided and he need to click on the save button. To see the store text he need to click on the load button. 

* If the user wants to store more information he can simply add it through the field provided and the added text will be appended to the already existing text stored.

* The StorageActivity.java file contains save and load methods to get the required functionality.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/12.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/13.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/14.PNG)

* The below is the action_bar.xml used to make the text align in center of the header of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/15.PNG)

* The below are the four xml files corresponding to the four .java files.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/16.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/17.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/18.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/19.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/20.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/21.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/22.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/23.PNG)

* The below is the AndroidManifest.xml file where we add the internet,GPS,record and storage permissions. I have also placed the token generated through google maps API in this xml file.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/24.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/25.PNG)

* The below are the xml files used for styling the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/26.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/27.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/28.PNG)

* The below is the build.gradle file where i have implemented the google plays services.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP4/Documnetation/29.PNG)

### Outputs:

* The below are the output screenshots explaining the working of the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/30.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/31.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/32.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/33.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/34.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/35.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/36.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/37.jpg)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/D1/38.jpg)

