Our architectural design for the app is based on a two tier architectural style where tier 0 is the **persistence layer** and tier 1 is the **UI layer**

In the **persistence layer**, we have the lamp server which contains MySQL, Apache server and PHP. This layer also provides interface to the **UI layer**

In the **UI layer** we only have an Android app is our user interface