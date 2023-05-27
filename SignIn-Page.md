# LoginPage Widget

The LoginPage widget is a StatefulWidget that represents the login page of the application.

## Properties
**onTap:** A callback function that is triggered when a specific event occurs.
Methods
**signIn:** A method that attempts to sign in the user using the provided email and password. It displays a loading indicator while the sign-in process is in progress and navigates to the Dashboard page upon successful sign-in. If an error occurs during the sign-in process, it displays an error message using the ErrorMessage method.
**ErrorMessage:** A method that displays an error message in an AlertDialog with a blue background.
Widget Tree
**The LoginPage widget** builds a Scaffold with a white background and a SafeArea as its body. Inside the SafeArea, there is a Center widget that wraps a SingleChildScrollView. 

Inside the SingleChildScrollView, there is a column with the following components:

An Image widget to display the app logo.
Padding with a container wrapping a TextField for the email address input.
Padding with a container wrapping a TextField for the password input.
Padding with a GestureDetector wrapping a container for the sign-in button.
Row with a GestureDetector and a Text widget for the "Forgot password?" option.
Padding with a row of Divider widgets and a Text widget for the "Or continue with" text.
SingleChildScrollView with an Image.asset widget for the Google sign-in option.
Row with a Text widget and a GestureDetector for the "Not a member? Register now" option.

The LoginPage widget provides a user interface for users to sign in to the application using their email and password. It also includes options for password reset and registration.