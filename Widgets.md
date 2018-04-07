VAMwp provides a large collection of widgets. This page of the Wiki provides an overview of all the widgets available, what they do and how they are named in VAMwp.

Widgets are roughly grouped in give groups:

1. *Airline widgets*: Widgets for presenting generic airline information such as latest flights, lists of routes, lists of hubs, etc. These widgets do not present information about specific pilots, hubs, routes, aircraft, etc.
2. *Aircraft widgets*: Widgets for presenting information about a specific aircraft.
3. *Airport widgets*: Widgets for presenting generic information about a specific airport.
4. *Hub widgets*: Widgets for presenting information about a specific hub such as a list of pilots based in a hub, a list of aircraft based at a hub, etc.
5. *Pilot widgets*: Widgets for presenting information about a specific pilot.

**Airline widgets**

These widgets present generic airline information such as airline statistics, latest flights and lists of routes.

There are 10 airline widgets.

*VAM Statistics*

Displays general airline statistics.

*VAM Latest Flights*

Displays the five most recent flights.

*VAM Newest Pilots*

Displays the five most recent pilots to join the airline.

*VAM Pilots Roster*

Displays a complete list of pilots in the airline.

*VAM Routes*

Displays a complete list of all routes.

*VAM Fleet*

Displays a complete list of all aircraft in the fleet.

*VAM Tours*

Displays a complete list of all tours defined by the airline.

*VAM Ranks*

Displays a complete list of airline ranks.

*VAM Awards*

Displays a complete list of airline awards.

**Aircraft Widgets**

These widgets present information about a specific aircraft and are designed to be used in an aircraft details/information page.

These widgets must be used on a page which receives the aircraft registry id in the `registry_id` URL parameter.

*VAM Aircraft Flights*

Displays a list of all flights by the aircraft specified in the `registry_id` URL parameter.

*VAM Aircraft Maintenance*

Displays the maintenance history of the aircraft specified in the `registry_id` URL parameter.

*VAM Aircraft Details*

Displays details of the aircraft specified in the `registry_id` URL parameter. These details include an image of the aircraft, its location and hub, hours flown, its booking and maintenance status and much more.

**Airport Widgets**

These widgets present information about a specific airport and are designed to be used in an airport information page providing weather, runway, frequency and other operational details of the airport.

These widgets must be used on a page which receives the airport ICAO in the `airport` URL parameter.

*VAM Airport Metar*

Displays current weather/conditions information (METAR/TAR) for the airport specified in the `airport` URL parameter.

*VAM Airport Map*

Displays a map and satellite image of the airport specified in the `airport` URL parameter. This widget uses Google Maps.

*VAM Airport Runways*

Displays a list of runways for the airport specified in the `airport` URL parameter.

*VAM Airport Frequencies*

Displays a list of frequencies for the airport specified in the `airport` URL parameter.

*VAM Airport Navaids*

Displays a list of near navigational aids for the airport specified in the `airport` URL parameter.

**Hub Widgets**

These widgets present information about a specific hub and are designed to be used in an hub details page providing the list of pilots, fleet and routes attached to a hub.

These widgets must be used on a page which receives the VAM hub ID in the `hub_id` URL parameter.

*VAM Airport Info*

Displays a link to the airport information page for the hub specified in the `hub_id` URL parameter.

*VAM Hub Details*

Displays details of the hub specified in the `hub_id` URL parameter. These details include the airport name, the number of pilots and the number of aircraft based at the hub.

*VAM Hub Routes*

Displays a list of routes to/from the hub specified in the `hub_id` URL parameter.

*VAM Hub Pilots*

Displays a list of pilots based at the hub specified in the `hub_id` URL parameter.

*VAM Hub Fleet*

Displays a list of aircraft based at the hub specified in the `hub_id` URL parameter.

*VAM Routes Map*

Displays a map of routes to/from the hub specified in the `hub_id` URL parameter. This widget uses Google Maps.

**Pilot Widgets**

These widgets present information about a specific pilot and are designed to be used in an pilot details page -- either an unauthenticated page receiving the pilot to display in a URL parameter or an authenticated page and using the user's callsign to display the pilot's detail.

These widgets must be used on a page which receives the VAM pilot ID in the `pilot_id` URL parameter or an a page where the user is logged into Wordpress and their callsign is their Wordpress user ID.

*VAM Pilot Profile*

Displays details of the pilot specified in the `pilot_id` URL parameter or for the logged in user if not specified. These details include name, callsign, hub, location and hours flown.

*VAM Pilot Flights*

Displays a list of flights flown by the pilot specified in the `pilot_id` URL parameter or for the logged in user if not specified.

*VAM Pilot Flights Map*

Displays a map of flights flown by the pilot specified in the `pilot_id` URL parameter or for the logged in user if not specified. The widget uses Google Maps.