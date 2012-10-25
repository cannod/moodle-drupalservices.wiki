## Requirements

* Drupal 7.x
* Views
* Services
* Services Views
* Libraries

## Procedure
* Enable Views module and dependencies.
* Enable Services module
* Enable Libraries module
* Enable REST server module
* Enable Services Views module

## Create the user views
Add a new view with the following details
Name: Moodle users
Show Users sorted by Unsorted

Configure the view
We need to create a view that displays the following custom key values.

* name
* uid
* firstname
* lastname
* city
* country
* email
* status

Click on + Add display and select Services.
Edit the default User: Name field and set Custom value key to "name" (without quotes). Apply.
Add the other fields and set the Custom value key's to those listed above. In this example, firstname and lastname have been added to the user profile. You could also use Address Field module or Profile 2 etc.

When completed you  










