These settings are designed to provide a rapid setup with a minimum number of steps to get a completed install. They assume that you have the ability to add and enable modules, and can make basic edits to your configuration files in both Moodle and Drupal.

## Prerequisites
The first thing you'll need to do is download the proper version of this plugin to the "auth" folder in Moodle. This will provide you with the plugin code you need for Moodle, and the "feature module" code you need for Drupal.

Once you have downloaded the proper version of the module, you'll need to copy the entire "drupal-features" folder to your Drupal installation's modules folder. (this should be sites/all/modules but you may have a different location in mind)

## Initial Drupal Configuration
Depending on how you've chosen to organize your moodle/drupal environment, you'll need to do some basic modifications to your Drupal site configuration in order for this to work. This is broken down into two options. subdomain based, or subdirectory based. These are described as follows:
### Subdomain Configuration
if you have chosen to set your site up using subdomains, your urls should look something like this:
moodle.example.com
drupal.example.com

or

training.example.com
www.example.com

The important thing is that each resource (moodle or drupal) is accessible directly via a sub domain. If this is the case, you'll need to modify your drupal settings.php file to tell it to share cookies across all subdomains. to do this find the following code block and make the following change:
```
/**
 * Drupal automatically generates a unique session cookie name for each site
 * based on its full domain name. If you have multiple domains pointing at the
 * same Drupal site, you can either redirect them all to a single domain (see
 * comment in .htaccess), or uncomment the line below and specify their shared
 * base domain. Doing so assures that users remain logged in as they cross
 * between your various domains. Make sure to always start the $cookie_domain
 * with a leading dot, as per RFC 2109.
 */
# $cookie_domain = '.example.com';
```

```
/**
 * Drupal automatically generates a unique session cookie name for each site
 * based on its full domain name. If you have multiple domains pointing at the
 * same Drupal site, you can either redirect them all to a single domain (see
 * comment in .htaccess), or uncomment the line below and specify their shared
 * base domain. Doing so assures that users remain logged in as they cross
 * between your various domains. Make sure to always start the $cookie_domain
 * with a leading dot, as per RFC 2109.
 */
$cookie_domain = '.example.com';
``` 

note that the $cookie_domain variable is now uncommented and contains a dot before the domain (be sure to use your domain and not "example.com" when you do this).

### Subdirectory based
This configuration is for moodle/drupal environments that occupy the same domain. You would use this if you have the following domain structure:
www.example.com
www.example.com/moodle

If Moodle lives as a subdirectory of your domain, regardless of name then you are using a subdirectory based configuration.

The nice part about this is, you are all set! no need to edit any Drupal configuration files!

## Configuring Drupal
You'll need to do the following steps regardless of the configuration set up above. This is the part where the actual Drupal site is configured to supply data to moodle when moodle requests it.

To begin, you will need to get a few additional modules. The following list is required at a minimum in order for this to work:

Features http://drupal.org/project/features
Views http://drupal.org/project/views
Services http://drupal.org/project/services
Service Views http://drupal.org/project/service_views

The only important module to enable in Drupal at this point is "Features UI". The next step is to decide which feature to enable.

There should be 4 features available:
1) "Fields Configuration" - This feature uses/requires the fewest modules in order to properly set up the correct configuration for Moodle to access Drupal.
2) "Fields with Pagination" - This feature will require you to add the "user revisions" module http://drupal.org/project/user_revisions . This will allow your sync script to receive any user updates and new users separately. Allowing for incremental updates to moodle users. This will have the country and city fields created using standard fields.
3) "Address Field Configuration" - This feature will require you to also add the "Address Field" module in order for this configuration to work.
4) "Address Field with Pagination" - This feature will require you to add the "user revisions" module http://drupal.org/project/user_revisions . This will allow your sync script to receive any updates and additions separately. Allowing for incremental updates to moodle users. This will have the country and city fields created using the address field.

You should enable the feature that works best for you and your Drupal site. Note that you cannot enable features that do not have all of their dependencies met! This means that if you want to use the address field method, but don't have the address field module, you cannot enable it!

Lastly, you'll need to create a user that this service can log in as. It shouldn't have any special permissions, just a user who's username and password you can be reasonably comfortable storing in moodle.

Thats it for the Drupal side of things!

## Configure moodle
In this step, you'll need to be comfortable enabling moodle plugins and following instructions on a screen. here's what to do:

1. enable the drupalservices auth plugin.
1. go to the configuration page for the drupalservices plugin.
1. fill out as much as you can, then hit save.
1. return to the configuration page, and read the status messages. Fix any problems that might be recommended, then hit save.
1. repeat steps 3 and 4 till everything says success.


