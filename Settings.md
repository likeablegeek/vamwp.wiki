VAMwp provides a single settings page in the Wordpress admin interface which is found at Settings > VAMwp.

This settings page provides three sections of settings which you can use:

1. *VAM Location*: Tells VAMwp where your VAM installation is relative to your Wordpress installation.
2. *VAM Database*: Tells VAMwp how to access your VAM database (as opposed to your Wordpress database).
3. *VAM URLs*: Tells VAMwp when to use URLs in your Wordpress site to replace pages in VAM.

**VAM Location**

The *VAM Location* contains a single setting: `VAM URL Path`. This should indicate the root-relative path to your VAM installation which, if you follow the typical installation pattern, will be `/vam/`.

You should set this value before attempting to use the VAMwp widgets.

**VAM Database**

The *VAM Database* section has four settings you need to provide in order to allow VAMwp to find and access your VAM (not Wordpress) MySQL database:

1. `VAM MySQL Server`: The hostname of your VAM MySQL server. If your MySQL database is on the same server as VAM and Wordpress, this is likely `localhost`.
2. `VAM MySQL DB Name`: This is the name of your VAM database and not your Wordpress database.
3. `VAM MySQL DB Username`: This is the username for accessing your VAM database and not your Wordpress database.
4. `VAM MySQL DB Password`: This is the password for accessing your VAM database and not your Wordpress database.

You need to set these four fields to make your widgets available for use. If these details are missing or incorrect and VAMwp cannot connect to your VAM database, then none of the widgets will be available in Wordpress.

**VAM URLs**
