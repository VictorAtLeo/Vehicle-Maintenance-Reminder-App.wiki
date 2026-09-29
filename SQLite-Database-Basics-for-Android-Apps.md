1. What Is SQLite?

SQLite is a database system that can be used to store information locally in an Android application. It allows an app to save information so that it can be retrieved later.

2. Why Are Databases Important?

Databases allow applications to organize, store, update, and retrieve information. When designing an app, developers should consider what information the application needs to save and how that information will be organized.

3. Plan the Database

Before creating a database, determine what information the application needs to store. For a Vehicle Maintenance Reminder app, the database could include:

Vehicle
• Vehicle ID
• Make
• Model
• Year
• Mileage

Maintenance
• Maintenance ID
• Vehicle ID
• Service type
• Date
• Mileage

Modification
• Modification ID
• Vehicle ID
• Part or modification
• Installation date

4. Create the Database

Android provides SQLite APIs that can be used to create and manage a database. A SQLite database contains tables that organize related information. The database should have a planned structure, including the names of tables and columns.

5. Insert Data

The application can insert information into the database when the user enters new information. For example, when a user records an oil change, the app can save the service type, date, mileage, and vehicle ID.

6. Read Data

The application can query the database to retrieve stored information. For example, the app could retrieve all maintenance records for a specific vehicle and display them in the Maintenance History screen.

7. Connect the Database to the App Design

The database and wireframes should be planned together. A wireframe shows what information the user will enter or view, while the database determines how that information will be stored.

For example:

Wireframe → Add Maintenance screen

User enters → Service, date, mileage

Database → Stores the maintenance record

History screen → Retrieves and displays the record

8. SQLite and Modern Android Development

SQLite provides direct database functionality, but Android recommends using Room as an abstraction layer over SQLite for many applications. Room can make working with local database information easier while still using SQLite underneath.

9. Database Security and Forensics

Application databases can contain information about user activity. Because of this, developers should consider how data is stored and protected. Database information can also be examined during digital forensic investigations.

10. GCP and App Development

Google Cloud Platform can be used for cloud-based services when an application needs information to be stored or accessed online. Local SQLite storage and cloud storage serve different purposes. SQLite can store information directly on the device, while a cloud service can allow information to be stored remotely and potentially accessed from multiple devices.

11. Basic Development Process

A simple database development process is:

1. Create the wireframe.
2. Determine what information the user needs to enter.
3. Identify what information needs to be stored.
4. Design the database tables and columns.
5. Create the database in Android Studio.
6. Insert information into the database.
7. Query the database to retrieve information.
8. Display the information in the application's interface.
9. Test that information is stored and retrieved correctly.

References

Android Developers. (n.d.). Save data using SQLite. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.). Guide to app architecture. https://developer.android.com/topic/architecture

Dhaduk, H. (2022, May 19). How to choose the right mobile app database for your application. Simform. https://www.simform.com/blog/mobile-app-developers-database-selection/

Grover, J., Praharaj, L., & Vidas, T. (2013). Android forensics: Automated data collection and reporting from a mobile device. Digital Investigation, 10(2), 126–137. https://doi.org/10.1016/j.diin.2013.04.001