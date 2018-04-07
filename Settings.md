VAMwp provides a single settings page in the Wordpress admin interface which is found at Settings > VAMwp.

This settings page provides four sections of settings which you can use:

1. *VAM Location*: Tells VAMwp where your VAM installation is relative to your Wordpress installation.
2. *VAM Database*: Tells VAMwp how to access your VAM database (as opposed to your Wordpress database).
3. *VAM URLs*: Tells VAMwp when to use URLs in your Wordpress site to replace pages in VAM.
4. *Google Maps*: Tells VAMwp your Google Maps API key.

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

The *VAM URLs* section is entirely optional and is used to indicate when you want to replace links to pages in the VAM portal itself with internal links within your Wordpress web site.

For instance, if you create a page to list your fleet in Wordpress using VAMwp, each aircraft displayed will link to the VAM aircraft details page for that aircraft (usually `/vam/index.php?page=plane_info_public`). If you then create a page with VAMwp in Wordpress to display aircraft details and the URL path for that page in Wordpress is `/operations/aircraft`, you would enter `/operations/aircraft` in the `Operations > Routes > Airport Information Page` field to cause VAMwp to change the links from the VAM aircraft details page to your new Wordpress aircraft information page.

Concrete examples of this are elsewhere in the Wiki when the creation of pages with VAMwp is described.

The key is, you can start using VAMwp without entering any values in this section of the settings page.

**Google Maps**

The *Google Maps* contains a single setting: `Google Maps API Key`. This should indicate the the Google Maps API Key issued specifically for your site.

You should set this value before attempting to use any of VAMwp's maps widgets.