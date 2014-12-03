The following instructions describe how to setup Drupal so that Moodle can connect to it.

In this example Drupal is installed at http://localhost and moodle is installed at http://localhost/moodle.

## Requirements
Versions of each module is listed for reference only as these were the versions when this documentation was created.
* Drupal
* Chaos tool suite (ctools) 7.x-1.x
* Moodle SSO 7.x-1.x
* Features 7.x-2.x
* Services 7.x-3.x
* User Revision 7.x-1.x
* Libraries 7.x-2.x

## Procedure
*Enable the Moodle SSO
## Create remote user
Create a Drupal user account that will be used by moodle to connect to Drupal. Assign this account to the "service-authentication" role.
In this example we'll create a user with name **remote**.

## Create user fields
Moodle uses the fields firstname, lastname,city, country etc. In Drupal, these are not available out of the box so we need to create these fields. The easiest method is to simply add these as normal fields.
* Add the fields here: _admin/config/people/accounts/fields_. Using plain text fields is fine for these.
* note: Moodle requires country to be a 2 Character value. larger values will break it.
* note: you should ideally backfill these values, but when imported, a city & country of "none", "no" will be used if the values supplied are empty.

Next to [[Installation Moodle Side]]
