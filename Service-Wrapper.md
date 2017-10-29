This sample demonstrates how simple it is to wrap an existing service and expose it on the DXL fabric.

In this particular case, the [OpenWeatherMap](http://openweathermap.org/) “current weather” data is exposed as a DXL service. This service wrapper delegates to the [OpenWeatherMap REST API](http://openweathermap.org/api).

The code for the sample is broken into two main sections.