The following instructions describe how to setup Drupal so that Moodle can connect to it.

In this example Drupal is installed at http://localhost and moodle is installed at http://localhost/moodle.

## Requirements
Versions of each module is listed for reference only as these were the versions when this documentation was created.
* Drupal 7.16
* Views 7.x-3.5
* Services 7.x-3.2
* Services Views 7.x-1.0-beta2
* Libraries 7.x-2.0
* Address field (optional) 7.x-1.0-beta3
* Addressfield Tokens (optional) 7.x-1.3

## Procedure
* Enable Views module and dependencies.
* Enable Services module
* Enable Libraries module
* Enable REST server module
* Enable Services Views module
* Enable Address field (optional)

## Create remote user
Create a role called remote-service and give this role permission to View user profiles. 

Create a Drupal user account that will be used by moodle to connect to Drupal and assign this account to the remote-service role.
In this example we'll create a user with name remote.

## Create user fields
Moodle uses the fields firstname, lastname,city, country etc. In Drupal, these are not available out of the box so we need to create these fields. The method I used was to use the module Address field and this will be described below.
* Add Postal address field at admin/config/people/accounts/fields. When configuring field ensure Name (First name, Last name) is checked in Format handlers.

## Create the user views
Add a new view with the following details
Name: Moodle users
Show Users sorted by Unsorted

Configure the view
We need to create a view that displays the following fields. The custom key values are in brackets.

```
User: Name (name)
User: Uid (uid)
User: Name and address (firstname)
User: Name and address (lastname)
User: Name and address (city)
User: Name and address (country)
User: E-mail (email)
User: Active (status) 
```

Click on + Add display and select Services.
Edit the default User: Name field and set Custom value key to "name" (without quotes). Apply.
Add the other fields and set the Custom value key's to those listed above. For the firstname, lastname, city and country fields, you could also use Address Field module. All of the fields listed above are required!

When completed you should have a preview that looks something like;
```
  0 => 
  stdClass::__set_state(array(
     'name' => 'admin',
     'uid' => '1',
     'firstname' => '1',
     'lastname' => '1',
     'city' => '1',
     'country' => '1',
     'email' => 'admin@noemail.com',
     'status' => '1',
  )),
```
The 1's (uid) in the values is OK. It's a bug in the preview I think. Don't worry it should work.

Set the following Filters
* User: Active (Yes)
* User: The user ID (exposed). This is "**The raw numeric user ID**".
**IMPORTANT**
Edit the User: The user ID filter and check to Expose this filter to visitors, to allow them to change it.
Also, in MORE, set Filter identifier to uid.

Set the Services: Path of the Services resource to muser. **NOTE: muser is hard coded into the moodle code so USE this path. I'll fix this soon**. Set the Access to the view based on role and only select the remote-service role.

Set the pager to display all items.

## Add endpoint
Go to admin/structure/services and add new service.
* Machine-readable name of the endpoint: moodle
* Server: REST
* Path to endpoint: drupalservice
* Check Session authentication

Click on Edit resources for the newly created service - moodle.
* Enable index for View: Moodle users (muser)
* Enable system -> connect
* Enable user -> login
* Enable user -> logout

Under the server tab, only enable the following.
* Response formatters:  json
* Request parsing:  application/json and application/x-www-form-urlencoded 

## Test in browser...
http://localhost/drupalservice/muser

This should show a list of all users with the fields we setup in the view.

Try adding the filter to filter on uid.
* http://localhost/drupalservice/muser?uid=1

This should return only one user. If you have more users, try with another uid.
* http://localhost/drupalservice/muser?uid=2

Get this working before proceeding.

Now login as remote user and try to browse to the /drupalservice/muser. Because this user has the remote-service role, the list of users should be displayed.

Next to [[Installation Moodle Side]]
