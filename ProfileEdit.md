# ProfileEdit Widget
The ProfileEdit widget is a StatefulWidget that represents the profile editing page of the application.

## Properties
nameController: A TextEditingController to manage the text entered in the name field.
emailController: A TextEditingController to manage the text entered in the email field.
passwordController: A TextEditingController to manage the text entered in the password field.
locationController: A TextEditingController to manage the text entered in the location field.
imageurl: A string variable to store the URL of the user's profile image.

## Methods
**_createUser:** A method that creates or updates the user profile with the provided information. It retrieves the user input from the text controllers and updates the Firestore document for the user with the new information.
**pickUploadImage:** A method that allows the user to pick an image from the device's gallery and upload it to Firebase Storage. It uses the ImagePicker package to select the image and the FirebaseStorage package to upload it.
**getUserInfo:** A method that retrieves the user's information from Firestore using the user's ID and listens for updates.
Widget Tree
**The ProfileEdit widget** builds a Scaffold with an AppBar and a Container as its body. The Container contains a ListView with the profile editing form.

## The form consists of:

* An image preview of the user's profile picture, which can be updated by tapping on it.
* Text fields for the user's name, email, password, and location.
* Buttons to delete the user's account and save the changes made to the profile.
* The text fields are implemented using the buildTextField method, which creates a TextField widget with appropriate styling and properties.

The ProfileEdit widget allows users to edit their profile information and update it in Firestore. It also provides an option to delete the user's account.