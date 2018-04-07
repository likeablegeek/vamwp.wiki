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

