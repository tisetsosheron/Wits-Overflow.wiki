# Login or Register Page

The Login or Register page is a crucial component of the Wits-Overflow Forum project. It provides users with the option to either log in or register for a new account. This documentation will guide you through the code implementation and functionality of this page.

## Code Overview:

import 'package:flutter/material.dart';
import 'package:wits_overflow/Pages/register.dart';
import 'package:wits_overflow/Pages/signin.dart';

class LoginOrRegister extends StatefulWidget {
  const LoginOrRegister({super.key, required bool showLogin});

  @override
  State<LoginOrRegister> createState() => _LoginOrRegisterState();
}

class _LoginOrRegisterState extends State<LoginOrRegister> {
  //Showing the Login Page
  bool showLogin = true;
  void togglePages() {
    setState(() {
      showLogin = !showLogin;
    });
  }

  @override
  Widget build(BuildContext context) {
    //if user is registered show login page
    if (showLogin) {
      return LoginPage(
        onTap: togglePages,
      );
    }
    //else show register page
    else {
      return Register(
        onTap: togglePages,
      );
    }
  }
}

## Code Explanation

1. The LoginOrRegister class extends StatefulWidget and represents the main widget for the Login or Register page.

2. The LoginOrRegister class takes a boolean parameter showLogin in its constructor. This parameter determines whether the login page or the registration page should be displayed initially.

3. The _LoginOrRegisterState class extends State<LoginOrRegister> and is responsible for maintaining the state of the LoginOrRegister widget.

4. The _LoginOrRegisterState class has a boolean variable showLogin which indicates whether the login page should be shown. Initially, it is set to true.

5. The togglePages method is called when the user taps on the "Register" or "Login" button. It toggles the value of showLogin, causing the page to switch between the login and registration views.

6. In the build method, the widget checks the value of showLogin. If it is true, the LoginPage widget is returned. Otherwise, the Register widget is returned.

7. Both the LoginPage and Register widgets are imported from their respective files, indicating that they are separate components in the project.

## Functionality

* The LoginOrRegister widget acts as a controller for displaying either the login or registration page based on the value of showLogin. Initially, the login page is shown. However, when the user taps on the "Register" button, the togglePages method is called, which updates the value of showLogin and triggers a rebuild of the widget. As a result, the registration page is displayed.

* Conversely, when the user taps on the "Login" button in the registration page, the togglePages method is called again, switching back to the login page.

## Conclusion
The Login or Register page provides users with the flexibility to choose between logging in and registering for a new account. By understanding the code implementation and functionality explained in this documentation, you can make any necessary modifications or enhancements to suit your project's requirements.
