## 1. Database
This platform was built with Google Cloud Platform's (GCP) Firestore Databases in mind.  These are NoSQL databases that are hosted on the GCP with good documentation and support for queries and management.  Follow the installation instructions for a walkthrough on setting up the Google Cloud API for use.  Additionally, this application requires 3 data collections (data buckets): "users", "devices", "chats" for use in the API and management of data.  

The benefit of NoSQL is its flexibility in data fields.  The order does not matter and creation/definition of all data fields is not required immediately.  A document is the name for pieces of data that contain data fields. Therefore the file structure in Google Firestore would be: collection/document/field  The explanation of each document for each data type is as follows:

## 2. Documents
"users" documents contain:
* name 
* username
* email
* password
* role
* admin
* doctors
* nurses
* patients

`user:  {
            "name": "Kim Hope",
            "username": "Botter",
            "role": "doctor",
            "admin": "Not an Admin",
            "DOB": "12/12/2004",
            "email": "re@jweeqi.com",
            "password": "sdadafet",
            "doctors": "Test Name",
            "nurses": "Joe Bob",
            "patients": ""
            }`


"devices" documents contain
* deviceName
* deviceType
* manufacturer
* patientName
* results

`device:     {"deviceName": "moderna01",
             "deviceType": "ekg",
             "manufacturer": "moderna",
             "hospital": "BU",
             "patientName": "Tim",
             "results": "44"
             },`

"chats" documents contain
* dest
* source
* recievedMsg
* sentMsg

`chat =     {"source": "bob",
            "dest": "Phil",
            "sessionID": "3",
            "msgID": "33132",
            "timestamp": "10:11",
            "msgContent": "hello!",
            }`

## 3. Platform Examples
Google Cloud Platform's Firestore Console

![image](https://user-images.githubusercontent.com/56003386/167359159-9e55344c-da22-4ff3-988b-3c0f4e75a689.png)

Example of users document:

![image](https://user-images.githubusercontent.com/56003386/167359309-6578fbd0-a4c3-4eca-b8bb-b2b82812ad09.png)

Example of chat document from both sender and receiver:

![image](https://user-images.githubusercontent.com/56003386/167359463-a994681e-7403-45cf-ad93-18ee6559ff7f.png)
![image](https://user-images.githubusercontent.com/56003386/167359473-a4e962dd-c052-4db0-8519-624301717bdd.png)

Example of device document:

![image](https://user-images.githubusercontent.com/56003386/167359371-dd494b2d-0450-4653-ba77-bc70c7780b11.png)
