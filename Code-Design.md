## UI/Logic Split
Android layouts are designed using XML resource files.  The arrangement of controls and elements on the screen are mostly oriented by nesting them within linear layouts and adding custom styling to these layouts.  For example, the buttons on this application use a color scheme that reflect a firebase-like theme and span the width of the activity.

Each screen is handled in an Activity and is mostly event-driven, responding to user interaction.  Buttons are captured from the XML layouts and events in response to user interaction are attached when the activity is created.  Activity files are responsible for validation in this application, preventing users from submitting empty/invalid input when trying to authenticate.  Activities are also responsible for handling any authentication duties to access the Index page of the app.

Some activities also make use of DialogFragments, in which sometimes it is not necessary to create a new activity for a small task, such as logging in.  However, since DialogFragments are lightweight, it is best to capture the DialogFragment itself and send it back to the host activity for processing through the use of Java interfaces, in which the host activity is required to implement a listener method as defined in the DialogFragment.

## Services
Since this app attempts to demonstrate a couple of ways Android applications can implement service-based authentication methods, I make use of the Google play-services and Firebase services offered by Google.

The google play-services authentication package offers support for Android applications needing a Google+ account to authenticate.  When the Google icon is tapped, a signInIntent is fired to allow the user to enter their Google credentials.  The googleSignInOptions builder allows requests to get user's ID, email, or profile picture for use throughout the entire app while the user is authenticated under their Google+ account.

The firebase authentication package offers out of the box classes for users who have signed up for a firebase account, accomplished by registering while running this app.  In addition to registration, the firebase authentication package includes methods for password reset, in which an email is sent to the address that the user registered under.  Signing in with a firebase account is event driven in which if the task is succesful, the firebase instance allows access to the user's display name and display email for use throughout the app. 

## Pages

![](C:\Users\James\Desktop\Screenshot_20180406-173150.png)