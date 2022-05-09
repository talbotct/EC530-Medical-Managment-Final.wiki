## 1. Overview
My application can be hosted on a service like Google Compute Engine or run locally for testing.  The app is meant to be connected to a Google Firestore NoSQL Database for its database management.  This allows for easy API calls for managing and accessing the data.  A user is able to create an account or login to an existing account and manage their medical data.  Below you will find a walkthrough of the main features of this application.

## 2. Home, Login, Signup Pages
Home Page: Default landing page when opening application

![image](https://user-images.githubusercontent.com/56003386/167353418-c6ec43b2-d0ca-480a-a699-e02057f6a064.png)

Login Page: If account information provided is invalid compared to database, will kick to home page with a warning

![image](https://user-images.githubusercontent.com/56003386/167353428-13649071-80f2-408d-a83e-6ac3ecba9312.png)

Signup Page: Allows for account creation, if account exists, it will prevent creation

![image](https://user-images.githubusercontent.com/56003386/167353455-aa4e2cc0-a8ae-4a4a-b9d8-e049d0a989e7.png)

Sign in Error: Invalid credentials are caught and prevented from use

![image](https://user-images.githubusercontent.com/56003386/167353447-b4782e3a-bdd2-4470-9a9a-cd335f515b82.png)

## 3. User Dashboard
Dashboard: Contains user information and allows for navigation to other pages to chat, update information and change devices
![image](https://user-images.githubusercontent.com/56003386/167354018-20427b84-4f9e-405d-a192-327433f03f24.png)

## 4. Update User Relationships
Updating Doctor, Nurse, Patient lists: Pressing those dashboard buttons will allow the user to input or remove users from their relationship lists

![image](https://user-images.githubusercontent.com/56003386/167354288-c07272a5-2bff-452f-8f72-4a875ad1610e.png)

Updated information is displayed on user dashboard: The same occurs for updated nurses or patients

![image](https://user-images.githubusercontent.com/56003386/167354423-b355585f-45f9-4f00-97b1-6cee1b81ae3e.png)

## 5. Medical Device Management
Medical Devices Creation: Devices can be added, altered and results input on this page

![image](https://user-images.githubusercontent.com/56003386/167354668-cf93f22d-a7f6-4d46-9171-d0089a6b16cb.png)

Device List: If a device is not associated with a patient it will not appear on their device list (BobSmith was the input user above, while this photo is from TalbotTaylor's dashboard)

![image](https://user-images.githubusercontent.com/56003386/167354871-09aa6904-daa9-47c5-a6f7-7beedbf50aa7.png)

Notice the correct username will result in the device appearing

![image](https://user-images.githubusercontent.com/56003386/167355028-0a12c801-dbca-447d-a25b-ea085e8522b4.png)
![image](https://user-images.githubusercontent.com/56003386/167355105-73e40170-6471-4171-85c9-7326ecf576ea.png)

## 6. Chat and Messaging
Chat and messages can also be accessed from the dashboard: The user can input a username to message and type their message

![image](https://user-images.githubusercontent.com/56003386/167355267-f0deffdf-8ae0-4902-921c-d0a013dcf2d2.png)

Receiving Messages:  The user can then wait for a message to be received from the other user.  Messages are stored in the database like user information and accessed during use.

![image](https://user-images.githubusercontent.com/56003386/167355418-b363c36d-1a42-4404-ace2-d0da6633302c.png)

