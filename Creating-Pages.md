In this section we will walk through two simple examples for creating pages with VAMwp to display VAM airline information in your web site.

The two examples:

1. Creating a page to display the airline's fleet of aircraft. This is comparable to the `/vam/index.php?page=fleet_public` page in a typical VAM site.
2. Creating a page to display details of a specific aircraft. This is comparable to the `/vam/index.php?page=plane_info_public` page in a typical VAM site.

**Creating the Fleet Page**

To create the fleet page we will be creating a Wordpress page (not post). We will be embedding the `VAM Fleet` widget in the body of the page using the [amr shortcode any widget](https://wordpress.org/plugins/amr-shortcode-any-widget/) plugin.

First we need to create a shortcode for the widget. When you install the [amr shortcode any widget](https://wordpress.org/plugins/amr-shortcode-any-widget/) plugin, a new sidebar is created called the `Widgets for Shortcodes` sidebar. This sidebar is not displayed anywhere but is just used to generate the shortcodes for widgets not used in other sidebars.

To create the shortcode for the `VAM Fleet` widget, there are three steps to follow on the Appearance > Widgets admin page:

1. Drag the `VAM Fleet` widget into the `Widgets for Shortcodes` sidebar.
2. Enter a title that you want to display for the widget on your site.
3. Click on `Save`.

After you save the widget, a shortcode will be displayed under the widget title that will look like this: `[do_widget id=vam_widget_fleet-2]`. The exact `id` may be different. Copy this shortcode as you will need it in the next part of the process.

Next we need to create the page to display the fleet:

1. Create a new page in Wordpress and give it whatever title you want.
2. Paste the shortcode into the body text of the page and publish the page.

The result is when you view the page it will display a list of your airline's fleet much like the example on the VAMwp reference site (https://www.finnairvirtual.fi/home/operations/fleet/).

The key point with this page is that the links in the table for the aircraft registry, hub and location all link out to the appropriate standard pages in your VAM installation. In this example, for instance, the link for the aircraft `OH-ATF` would be to https://www.finnairvirtual.fi/vam/index.php?page=plane_info_public&registry_id=OH-ATF.

In order to avoid linking out to these standard VAM pages, we want to create pages with VAMwp in Wordpress to replace those standard VAM pages. The following example creates just such a page for the aircraft details.

**Creating the Aircraft Information Page**

Now we want to create a page to display aircraft information details for a specific aircraft. This page will need to receive the aircraft ICAO through the `airport` URL parameter but as we will see later, VAMwp will handle this automatically for us.

To do this we will be embedding widgets in the body of the page using the [amr shortcode any widget](https://wordpress.org/plugins/amr-shortcode-any-widget/) plugin and creating a custom sidebar for the page using the [Simple Page Sidebars](https://wordpress.org/plugins/simple-page-sidebars/) plugin.

The first step is to create shortcodes for the widgets we want to include in main body of the page. We will include these widgets in the main body:

* `VAM Aircraft Flights`
* `VAM Aircraft Maintenance`