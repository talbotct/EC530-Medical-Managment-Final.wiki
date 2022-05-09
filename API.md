## 1. Overview
This API was developed using a Flask and Flask_Restful framework.  It supports GET, POST, PUT and DELETE requests for managing the various Users, Devices and Chats.  The application can do this similarly to the direct API calls in the framework of the application.  The .json format works best for the Google Firestore database which is why my API calls are done in this manner.  

Below are some examples of requests of different types for each document type.  All 4 types of requests are supported for each even if not shown visually.  For an explanation of the different data fields used by each section please see the Data Management page of the wiki.

## 2. Users

`api.add_resource(userList, '/user/')`

`api.add_resource(user, '/user/<string:username>')`

Example GET request using username to find target:

![image](https://user-images.githubusercontent.com/56003386/167360282-4594bd89-099d-40ca-b758-e97cc658fff7.png)

Example POST request in the .json format:

![image](https://user-images.githubusercontent.com/56003386/167361844-a842bcd8-3d7a-4293-9580-b3a0ef8a8cf2.png)


## 3. Chats
`api.add_resource(chatList, '/chat/')`

`api.add_resource(chat, '/chat/<string:chatID>')`

Example GET request for chats, document ID automatically assigned from Firestore can also be used for accessing:

![image](https://user-images.githubusercontent.com/56003386/167363333-b3364a74-3b3b-4c03-8aff-ed1b7235d5c6.png)

Example PUT request for chats, you can see the database change in real time:

![ezgif-4-2f951a8853](https://user-images.githubusercontent.com/56003386/167364588-84126931-49ec-4d5a-9fdb-b5bd52e65a0a.gif)

## 4. Devices
`api.add_resource(deviceList, '/device/')`

`api.add_resource(device, '/device/<string:deviceID>')`

Example GET request for devices, document ID automatically assigned from Firestore can also be used for accessing:
![image](https://user-images.githubusercontent.com/56003386/167361763-2a0fcd49-d4f0-4227-9af8-785c7bc58948.png)

Example DELETE request for a device (gif):

![ezgif-4-2bf8302be4](https://user-images.githubusercontent.com/56003386/167363067-93a9ad6e-fcb7-43f2-9db2-cbe6e2e6c7ab.gif)

## 5. Cloud Hosting
The API and web application were both hosted on Google Cloud Platform's Compute Engine.  This was easy to do since the code was already on the Google Cloud Platform environment.  This was taken down after making it work as I was being charged.  In the future perhaps I could make a container for it to deploy even easier.

VM hosting on Compute Engine:

![VMhost](https://user-images.githubusercontent.com/56003386/167365733-7efb4484-3ab4-420a-a7df-2393da8cdb92.png)

API and App on Compute Engine accessed on my browser:

![ec0873a8837805c58845b97fe69cf688](https://user-images.githubusercontent.com/56003386/167365875-4ecc719e-9573-4481-9865-8bab6305d6d7.jpg)

