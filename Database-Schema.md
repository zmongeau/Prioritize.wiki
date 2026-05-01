# Purpose
With our app, we wanted our database to be able to store any data being submitted by the user. This includes the data made for their profiles, information about the tasks they create, and any reviews of the app that they may leave. This is so we can collect and store any necessary information that may be important to document from the user

# Database Diagram

# Collections and Documents
In the database, we utilize three separate collections. TaskData, which collects the data for tasks created by the user. UserData, which collects information from the user for their profile. Lastly, we have ratings, which collects the user feedback and ratings based on how they would rate the app. Inside of each collection, there are documents that contain all the data being provided by the user. Each individual document stores either the task data, user data, or rating, depending on the collection holding the documents

# Fields and Data Types 
In our TaskData collection, our documents have several fields based on the information that the user submits when creating their tasks. These include the task title, description, label, priority level, and due date. In addition to these, there is also a field for the completion status. If the task has not been completed, the value is set to false. Conversely, if the task has been completed, it will be set to true. With our priority level field, we store different numerical values based on the priority level the user selects (0 for low priority, 1 for medium priority, 2 for high priority). With our UserData collection, all the fields in each document hold the information given to us by the user upon completion of their profile. This includes their display name, username, email, birthdate, and profile photo URL. This allows us to store all the information provided to us by the user to remember their profile. With our ratings collection, we store the feedback from the user, the star rating they give the app, the timestamp of when their submitted their review, and the email of the user that left the review. This allows to see how the users currently feel about the app and see what changes they would like to see happen in the app. 

# JSON Schema
{
  "indexes": [
    {
      "collectionGroup": "TaskData",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "user",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "completed",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "due_date",
          "order": "DESCENDING"
        }
      ]
    },
    {
      "collectionGroup": "TaskData",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "user",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "completed",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "due_date",
          "order": "ASCENDING"
        }
      ]
    },
    {
      "collectionGroup": "TaskData",
      "queryScope": "COLLECTION",
      "fields": [
        {
          "fieldPath": "user",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "completed",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "due_date",
          "order": "ASCENDING"
        },
        {
          "fieldPath": "priority",
          "order": "DESCENDING"
        }
      ]
    }
  ]
}

