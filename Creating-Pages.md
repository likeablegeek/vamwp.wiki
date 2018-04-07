In this section we will walk through two simple examples for creating pages with VAMwp to display VAM airline information in your web site.

The two examples:

1. Creating a page to display the airline's fleet of aircraft. This is comparable to the `/vam/index.php?page=fleet_public` page in a typical VAM site.
2. Creating a page to display details of a specific aircraft. This is comparable to the `/vam/index.php?page=plane_info_public` page in a typical VAM site.

The same principles work for creating any general information page or pilot/aircraft/airport/hub-specific information page.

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

To do this we simply drag these widgets into the `Widgets for Shortcodes` sidebar, give them titles and save them just as we did for the `VAM Fleet` widget in the previous example. You will want to copy the shortcodes for use in the page in the next step.

Next we need to create a new Wordpress page and give it an appropriate title and then perform two steps:

1. Past the shortcodes for the two widgets `VAM Aircraft Flights` and `VAM Aircraft Maintenance` into the body text of the page.
2. In the page editor find the `Sidebar` box on the right side and click on `Enter New` and then enter a name for the page's custom sidebar such as `Airport Information Sidebar` and click the `Update` button in the `Sidebar` box.
3. Publish the page. Make a note of the Permalink for the page -- we are interested in the root-relative path of the link for the page so if the URL is `http://www.mydomain.com/ops/airport-info`, the part we are interested in is `/ops/airport-info`.

Now we return to Appearance > Widgets and we place the `VAM Aircraft Details` widget into the `Airport Information Sidebar`, give it a title and save it.

The last step is to tell VAMwp that we have a Wordpress page to use to display aircraft details instead of the standard VAM page. To do this we go to the VAMwp settings page and find the URL in the *VAM URLs* section for `Operations > Fleet > Aircraft Details Page` and enter the root-relative path of the Permalink we noted about (`/ops/airport-info`) and save the change.

Now if you reload the fleet page you created in the previous section and click the link for an aircraft you should see the aircraft details displayed in your Wordpress page we just created instead of the default VAM page we saw before. That is the link now should be to `/ops/airport-info?airport=OH-ATF`.