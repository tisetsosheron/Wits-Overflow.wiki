# ResetPassword Widget
The ResetPassword widget is a StatefulWidget that represents the password reset page of the application.

## Properties
_emailController: A TextEditingController to manage the text entered in the email field.
Methods
dispose: A method that disposes of the _emailController when the widget is removed from the widget tree.
resetPassword: A method that sends a password reset email to the provided email address. It uses the sendPasswordResetEmail method from FirebaseAuth to send the reset email. It displays an AlertDialog to inform the user about the status of the password reset request.
Widget Tree
The ResetPassword widget builds a Scaffold with an AppBar and a Container as its body. The Container contains a Center widget that wraps a SingleChildScrollView. 
Inside the SingleChildScrollView, there is a column with the following components:

An Image widget to display the app logo.
A Padding widget with a column of Text widgets providing information about the password reset process.
A Padding widget with a Container wrapping a TextFormField for the email address input.
A Padding widget with a GestureDetector wrapping a Container for the reset button.
The email address input is implemented using a TextFormField widget, which uses the _emailController to manage the entered text. The reset button is wrapped in a GestureDetector and triggers the resetPassword method when tapped.

The ResetPassword widget provides a user interface for users to reset their password by entering their email address and receiving a password reset link via email.