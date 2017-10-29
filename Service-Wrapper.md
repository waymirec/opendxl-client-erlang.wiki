This sample demonstrates how simple it is to wrap an existing service and expose it on the DXL fabric.

In this particular case, the [OpenWeatherMap](http://openweathermap.org/) “current weather” data is exposed as a DXL service. This service wrapper delegates to the [OpenWeatherMap REST API](http://openweathermap.org/api).

The code for the sample is broken into two main sections.

## Service Wrapper
The service wrapper registers a RequestCallback that will be invoked when "current weather" query Request messages are received.

The actual query (which can be weather by zip code, location, city, etc.) is extracted from the Request message's payload attribute.

The [OpenWeatherMap REST API](http://openweathermap.org/api) is invoked via HTTP with the query that was received in the DXL request message's payload.

A DXL Response message is created with a payload containing the result of invoking the [OpenWeatherMap REST API](http://openweathermap.org/api) and sent back to the invoking DXL client via dxlc:send_response.

    {ok, Client} = dxlc:start(Config),

    inets:start(),
    Fun = fun({message_in, {_, Message, ClientIn}}) ->
              #dxlmessage{payload=Payload} = Message,
              HttpRequest = {build_url(Payload), [{"Content-Type", "application/json"}]},
              {ok, {{_Version, ResultCode, ReasonPhrase}, _Headers, Body}} = httpc:request(get, HttpRequest, [], []),
              case ResultCode of
                  200 -> dxlc:send_response(ClientIn, Message, list_to_binary(Body));
                  _ -> dxlc:send_error(ClientIn, Message, #dxlmessage{error_code = ResultCode, error_message = ReasonPhrase})
              end,
              ok
          end,

    inets:start(),
    ServiceRegistry = #service_registration{type = ?SERVICE_NAME, topics=#{?SERVICE_CURRENT_WEATHER_TOPIC => Fun}},
    lager:info("Registering service: ~s", [ServiceRegistry#service_registration.type]),
    {ok, ServiceId} = dxlc:register_service(Client, ServiceRegistry, 10000),

    receive
        _ ->
            dxlc:deregister_service_async(Client, ServiceId),
            exit(normal)
    end,
    ok.

## Service Invoker
The following sample shows how the service shown above can be invoked over DXL.

A DXL Request message is created and its payload is set to the query (zip code, location, city, etc.) to perform against the OpenWeatherMap REST API.

A synchronous request is sent to the DXL service via dxlc:send_request.

The results of the query are extracted from the Response that was received and displayed.

    {ok, Client} = dxlc:start(Config),
    Response = dxlc:send_request(Client, ?SERVICE_CURRENT_WEATHER_TOPIC, <<"zip=97140,us">>),
    case Response of
        #dxlmessage{type = response, payload = Payload} -> 
            io:format("Response: ~p.", [dxl_util:json_bin_to_term(Payload)]);
        #dxlmessage{type = error, error_code = ErrCode, error_message = ErrMsg} ->
            io:format("Error: ~p (~p).", [ErrMsg, ErrCode]).
    end,
