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
We need to create a view that displays the following info.

`
  0 => 
  stdClass::__set_state(array(
     'name' => 'admin',
     'uid' => '1',
     'firstname' => '1',
     'lastname' => '1',
     'city' => '1',
     'country' => '1',
     'email' => 'support@yogamandir.com.au',
     'status' => '1',
  )),
`
Click on + Add display and select Services.









