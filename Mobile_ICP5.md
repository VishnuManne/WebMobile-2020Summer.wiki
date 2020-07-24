# Mobile_Lesson5: Working with SQLite and Firebase

## Name:
Vishnu vardhan reddy Manne

## Class ID:
22

## Student ID:
16290738

## Lesson Overview:
In this lesson, we are going to discussSQLite and Firebase databases.

## Programming Elements:
SQLite, Firebase and CRUD operations in both databases

## In Class Programming(ICP):

**SQLite:**

1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI

2. Add ANY ONE OF THE following functionalities to the app:

* Log out
* Delete feature

### Source Code:

* This ICP involves the usage of SQLite database which is an open source embedded database. We were provided with the source code for an application that contains Employee and Employer activity. 

* The Employer activity consists of the fields like: Company Name, Description and Established date and the Employee activity consists of the fields like:Employee first name, Last name, DOB, Job Role, Joining Date and Company Name.

* We were asked to add the delete functionality to delete Employee and Employer details from the application and also update functionality to update the Employee details.

* The below is the source code for EmployerActivity.java class. I have added the deleteFromDB() function in order to delete the records from the database. 

* I have created a instance for the database and used the Where clause to select the record to be deleted and after deleting the record an appropriate message is displayed on the screen. 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/1.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/2.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/3.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/4.PNG)

* The below is the source code for EmployeeActivity.java class. I have added UpdatetoDB() and deletefromDB() functions for deleting and updating the employee records.

* Then i have created instances for the database and used the Where clause to select the record to be deleted or updated and after performing the operation on the record an appropriate message is displayed on the screen.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/5.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/6.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/7.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/8.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/9.PNG)

* The below are the XML files for the EmployeeActicvity.java and EmployerActivity.java classes. 

* In the activity_Employer i have added the delete button and in the activity_employee xml file i have added update and delete buttons.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/10.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/11.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/12.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/13.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/14.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/15.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/16.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/17.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/18.PNG)

* The below is the code inorder to arrange the text in center of the header field in the application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/19.PNG)

* The below are the output screenshots of the application explaining the working of Employer Activity.

* The home page of the application consists of Employee Activity and Employer Activity buttons. When we click on the Employer Activity button then it will get redirected to the Employer portal.

* Here we need to fill in the details if we miss any of the fields then the data cannot be saved to the database. After filling all the fields then we need to click on the save button to save the record to the database.

* Then we can click on the search  button to view the data saved to the database in the list view. When we click on the delete button the data will be deleted from the database and nothing will be displayed in the List view. 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/20.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/21.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/22.PNG)

* The below are the screenshots explaining the Employee Activity working.

* After filling all the fields we need to click on the save button to save the record to the database and then we need to click on the search button to see the record.

* We can change the fields with correct information and click on the update button. I have changed the job description from 'developer' to 'tester' using the update button.

* Then i have performed the delete operation by clicking on the delete button. 

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/23.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/24.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/25.PNG)

**Firebase:**

1. Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI

2. Add ANY ONE OF THE following functionalities to the app:

* Log out
* Delete feature

### Source Code: 

* Firebase is a service designed for real time collaborative applications. In this ICP we were asked to add either 'logout' or 'delete' feature to the application. 

* I have added Logout Feature to the application. 

* In the HomeActivity.java file i have added the functionality for Logout button. When we click on the logout button we will get redirected from home page to sign in page.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/26.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/27.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/28.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/29.PNG)

* The below are the XML files showing the layouts of the application:

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/30.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/31.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/32.PNG)

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/33.PNG)


* The below are the output screenshots of the application. The home page of the application consists of two buttion 'signin' and 'signup'. Already registered users can directly login into the application using their credentials and new users need to click on the signup button here.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/34.PNG)

* Once we click on the signup button then it will get redirected to the below page where we need to fill the fields like Firstname, Lastname, Email, and password. There is an option to add the profile picture and the user can select the pictures present in the Gallery or he can capture the one by by using the camera option.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/35.PNG)

* Once we signup for the application we will be redirected to sign in page where we need to enter our Email and password used during the signup and then we need to click on the sign in button

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/36.PNG)

* Once we sign in into the application we can save our name and phone number.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/37.PNG)

* If we forgot our password 'forgot password' option can be used to send necessary details for changing the password to the user.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/38.PNG)

**Optional Work:**

* I have created google-services.json file by creating an project in the firebase console and used the JSON file in the android application. While creating the project in the firebase console i have given the same package name that i used in the android application.

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/39.PNG)

* The Email id's of the users who performed sign up activity on the application can be seen in the firebase as below:

![](https://github.com/VishnuManne/WebMobile-2020Summer/blob/master/Mobile_ICP5/Documentation/40.PNG)