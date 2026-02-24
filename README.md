CS 360 – Weight Tracking App
This repository contains my CS 360 mobile weight tracking app, developed in Android Studio using Java and SQLite. The app lets users log their weight over time, stay aware of their current weight, and support their personal health and fitness goals through simple, user‑centered screens.

App Overview
The weight tracking app allows users to record their weight on a regular basis and view their past entries in one place. By keeping their current and historical weight visible, the app helps users monitor progress toward their goals and make more informed decisions about their health.

Features and Screens
The app focuses on a small set of clear, purposeful screens:

Login screen for secure access to a user account.

Home screen with buttons to add a new weight entry and set or update a weight goal.

History screen that displays past weight entries from the SQLite database in an easy‑to‑read format.

The UI is designed to be simple and direct, with clearly labeled buttons and intuitive navigation so users can quickly log their weight and review their progress without unnecessary complexity.

Technologies Used
Language: Java

Platform: Android Studio

Data storage: SQLite database for persistent weight entries and related data

Module Eight Reflection
App requirements, goals, and user needs
The goal of this app is to help users track their weight over time so they can stay aware of their current weight and make progress toward personal health or fitness goals. It addresses the user need to easily record, review, and reflect on their weight in a structured way rather than relying on memory or scattered notes.

Screens, features, and user‑centered UI
To support these needs, the app includes a login screen, a home screen with options to add weight and set a goal, and a history screen that shows stored entries from the database. Each screen uses straightforward labels and layouts so users always know what actions are available, and the flow from logging in to adding weight to viewing history is kept as simple as possible. This user‑centered approach reduces friction and helps users focus on their goal instead of struggling with the interface.

Coding approach, techniques, and future use
When coding the app, I organized the work around the main screens and core features, building the basic UI first and then connecting that UI to the underlying logic and database operations. I paid attention to keeping the code structure clear and organized so each part of the app (UI, data handling, navigation) had a defined place. This structure makes the code easier to read, debug, and extend, and the same approach will be useful in future projects where maintainability and clarity are important.

Testing and what it revealed
I tested the app by running it in the Android emulator and walking through typical user actions, such as logging in, adding a weight entry, and checking the history list. I tried different values and repeated actions to make sure the app stored data correctly in SQLite and displayed it as expected on the history screen. This testing helped confirm that the main flows worked reliably and that the app behaved consistently when users interacted with it in normal ways.

Innovation and overcoming challenges
Across the design and development process, one key challenge was connecting the UI to the SQLite database in a clean and reliable way. I had to think carefully about how to structure the database interactions and how to pass data between screens so that entries were saved and retrieved correctly. Working through this challenge helped me improve how I design the connections between interface components and data storage in a mobile app.

Area of particular success
A part of the app where I was particularly successful was the overall code structure. I demonstrated my knowledge of organizing an Android project by separating responsibilities, keeping the logic manageable, and making the flow between activities and database operations clear. This strong structure provides a solid foundation for maintaining the app and adding new features in the future.
