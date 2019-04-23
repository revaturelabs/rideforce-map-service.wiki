Architecture
	
The server-side components of Map:
Maps package:
Application - starting point of Spring application.
ApplicationConfig - main application configuration class.
Beans package:
CachedLocation - a cached lookup for geocoding information (address string/geographic coordinates).
ResponseError - error type in conjunction with an HTTP error status; used with controller methods.
Route - the distance and duration of the route.
Controllers package:
AddressController - controller to obtain an address.
ErrorController - controller to handle errors and exceptions.
LocationController - controller to obtain a location.
MapsTestController - controller for testing.
RouteController - controller to handle the routes.
Repository package:
LocationRepository - interface that provides CRUD functionality of CachedLocation.
Service package:
LocationService - constructor that sets GeoApiContext and is used during unit testing of the service.
RouteService - the route service.

Validate package:
Validate - handles issues when users ignore/bypass the autocomplete functionality of Google Maps to make the input uniform
