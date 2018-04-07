Basic installation is straightforward:

1. Install the plugin by installing through Wordpress itself from the Wordpress plugin directory (coming soon) or
upload the plugin contents available in the VAMwp GitHub repository to a folder called `vamwp` in `/wp-content-plugins`.
2. In the Wordpress administration interface visit Settings > VAMwp to configure the following settings:
the URL path to your VAM instance (typically `/vam/`), your VAM MySQL server hostname, database name,
username and password to allow the plugin to access your VAM database.
3. Place and use VAMwp widgets in your site as with any other Wordpress widgets.

The key point is that you need to install Wordpress, VAMwp and VAM itself in a single site with a common base URL and document root.

The recommended structure is:

1. Wordpress lives in the document root and is served up from your base URL such as `http://www.mydomain.com/`, and
2. VAM lives in the `/vam/` subdirectory under the document root so that the VAM URL is `http://www.mydomain.com/vam/`.

More detailed instructions on the [various settings options][[Settings]], the available widgets, how to use widgets, how to build pages and more are in other sections of the Wiki.