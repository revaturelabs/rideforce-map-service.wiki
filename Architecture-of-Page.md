## The server-side components of Map:
### Maps package:
* _Application_- starting point of Spring application.
* _ApplicationConfig_ - main application configuration class.
### Beans package:
* _CachedLocation_- a cached lookup for geocoding information (address string/geographic coordinates).
* _ResponseError_- error type in conjunction with an HTTP error status; used with controller methods.
* _Route_ - the distance and duration of the route.
### Controllers package:
* _AddressController_ - controller to obtain an address.
* _ErrorController_ - controller to handle errors and exceptions.
* _LocationController_ - controller to obtain a location.
* _MapsTestController_ - controller for testing.
* _RouteController_ - controller to handle the routes.
### Repository package:
* _LocationRepository_ - interface that provides CRUD functionality of CachedLocation.
### Service package:
* _LocationService_ - constructor that sets GeoApiContext and is used during unit testing of the service.
* _RouteService_- the route service.

### Validate package:
* _Validate_ - handles issues when users ignore/bypass the autocomplete functionality of Google Maps to make the input uniform
