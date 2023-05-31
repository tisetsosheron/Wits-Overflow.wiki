# getMainComments Class

The getMainComments class is a widget that retrieves the main comment data from a Firestore collection.

## Properties

* documentId: A required string property that represents the document ID of the main comment.
* commentId: A required string property that represents the comment ID associated with the main comment.

## Methods

build(BuildContext context): A required method that builds the widget tree and returns a Text widget displaying the main comment content. It asynchronously fetches the main comment data from Firestore using the provided document ID and comment ID.

## Usage

To use the getMainComments widget, follow these steps:

* Instantiate the getMainComments widget and provide the required documentId and commentId parameters.
* Within the widget tree, place the getMainComments widget in the desired location.
* The getMainComments widget will asynchronously fetch the main comment data from Firestore and display it as a Text widget once the data retrieval is complete.

Example:

getMainComments mainComments = getMainComments(documentId: '12345', commentId: '67890');
return Scaffold(
  appBar: AppBar(
    title: Text('Main Comments'),
  ),
  body: Center(
    child: mainComments,
  ),
);
The getMainComments widget provides a convenient way to retrieve and display main comment data from Firestore in the Flutter application. 