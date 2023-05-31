# ModeratorHome Class
The ModeratorHome class is a StatefulWidget that represents the home screen for a moderator user. It provides features such as switching between light and dark mode, displaying user profile information, logging out, and showing statistics related to questions.

## State
* _ModeratorHomeState: The state class for the ModeratorHome widget.

## Methods:

* answer(String username): A method that navigates to the CounterScreenState widget and passes the current username as a parameter.

* getUserName(): A method that retrieves the username of the current user from Firestore and invokes the answer method with the obtained username.

* countDocuments(): A method that retrieves the count of documents (questions) from the Firestore collection 'mainquestions' and updates the count variable.

* toprofile(): A method that navigates to the ProfileEdit widget.

* initState(): A lifecycle method that is called when the widget is first inserted into the widget tree. It initializes the widget's state and retrieves the count of documents.

* build(BuildContext context): A method that builds the widget tree and returns a Scaffold widget containing the app bar, drawer, and the body of the home screen. It also includes statistics related to questions, such as the number of questions recently asked and the number of questions answered.

## Usage
To use the ModeratorHome widget, follow these steps:

* Instantiate the ModeratorHome widget and place it in your app's widget tree.
ModeratorHome moderatorHome = ModeratorHome();
return MaterialApp(
  home: moderatorHome,
);
* The ModeratorHome widget will display the home screen for the moderator user, including options to switch between light and dark mode, view user profile, and log out. It will also show statistics related to questions.