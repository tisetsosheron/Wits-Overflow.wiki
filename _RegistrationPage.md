# External Documentation: Register Widget
The Register widget is a Flutter component that provides a user registration functionality for the WitsOverflow Forum project. It allows users to create an account by providing their email address, password, and confirming the password. The widget also includes options to select a user role (either "Moderator" or "RegularUser") and provides validation and error handling for the registration process.

## Usage
## To use the Register widget, follow these steps:

1. Import the required dependencies:

* import 'package:firebase_auth/firebase_auth.dart';
* import 'package:flutter/material.dart';
* import 'package:fluttertoast/fluttertoast.dart';
* import 'package:wits_overflow/Pages/signin.dart';

2. Define the Register widget class, extending StatefulWidget:

class Register extends StatefulWidget {
  final void Function()? onTap;
  const Register({super.key, required this.onTap});

  // Add constructor and other methods if needed

  @override
  State<Register> createState() => _RegisterState();
}

3. Define the _RegisterState class, extending State<Register>:

class _RegisterState extends State<Register> {
  // Add class variables and controllers here

  // Implement the Register() method and other helper methods

  @override
  void dispose() {
    // Dispose any controllers or resources used by the widget
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // Build and return the widget's UI
    return Scaffold(
      // Scaffold configuration and UI structure
      // ...
    );
  }

  // Other methods and helper functions
}

## Constructor
The Register widget requires the following parameter in its constructor:
onTap (required): A function that will be called when the user taps the registration button. This function should handle the registration process.

## Public Methods
The Register widget doesn't define any public methods that can be directly accessed from outside the widget.

## Widget Interaction
The Register widget interacts with the following components and services:

FirebaseAuth: The widget uses the FirebaseAuth instance to create a user account with the provided email and password.
Fluttertoast: The widget displays toast messages using the Fluttertoast library to provide feedback to the user during the registration process.
LoginPage: The widget navigates to the LoginPage when the user taps the "Already have an account? Login now" link.



