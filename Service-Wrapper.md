This sample demonstrates how simple it is to wrap an existing service and expose it on the DXL fabric.

In this particular case, the [OpenWeatherMap](http://openweathermap.org/) “current weather” data is exposed as a DXL service. This service wrapper delegates to the [OpenWeatherMap REST API](http://openweathermap.org/api).

The code for the sample is broken into two main sections.

## Service Wrapper
The service wrapper registers a RequestCallback that will be invoked when "current weather" query Request messages are received.

The actual query (which can be weather by zip code, location, city, etc.) is extracted from the Request message's payload attribute.

The [OpenWeatherMap REST API](http://openweathermap.org/api) is invoked via HTTP with the query that was received in the DXL request message's payload.

A DXL Response message is created with a payload containing the result of invoking the [OpenWeatherMap REST API](http://openweathermap.org/api) and sent back to the invoking DXL client via dxlc:send_response.
