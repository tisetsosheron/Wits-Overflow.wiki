# getMainQuestion Class
The getMainQuestion class is a widget that retrieves the main question data from a Firestore collection based on the provided document ID.

## Properties

documentId: A required string property that represents the document ID of the main question.

## Methods
build(BuildContext context): A required method that builds the widget tree and returns a Text widget displaying the main question content. It asynchronously fetches the main question data from Firestore using the provided document ID.

## Usage
To use the getMainQuestion widget, follow these steps:

* Instantiate the getMainQuestion widget and provide the required documentId parameter.
* Within the widget tree, place the getMainQuestion widget in the desired location.
* The getMainQuestion widget will asynchronously fetch the main question data from Firestore and display it as a Text widget once the data retrieval is complete.

Example:

getMainQuestion mainQuestion = getMainQuestion(documentId: '12345');
return Scaffold(
  appBar: AppBar(
    title: Text('Main Question'),
  ),
  body: Center(
    child: mainQuestion,
  ),
);

The getMainQuestion widget provides a convenient way to retrieve and display the main question data from Firestore in this application. 