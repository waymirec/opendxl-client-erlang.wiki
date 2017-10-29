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

## Output
The output should appear similar to the following (query for the current weather for zip code 97140):

    C02VCDMNHTD6:opendxl-client-erlang cwaymire$ rebar3 shell
    ===> Verifying dependencies...
    ===> Compiling dxlclient
    Erlang/OTP 20 [erts-9.1.2] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:0] [hipe] [kernel-poll:false] [dtrace]

    Eshell V9.1.2  (abort with ^G)
    1> openweather_service_invoker:start().
    Reading configuration from file: /source/opendxl/opendxl-client-erlang/test/dxlclient.config.
    Response: #{<<"base">> => <<"stations">>,
                <<"clouds">> => #{<<"all">> => 1},
                <<"cod">> => 200,
                <<"coord">> => #{<<"lat">> => 45.35,<<"lon">> => -122.86},
                <<"dt">> => 1509262080,<<"id">> => 0,
                <<"main">> =>
                    #{<<"humidity">> => 100,<<"pressure">> => 1016,
                      <<"temp">> => 282.16,<<"temp_max">> => 284.15,
                      <<"temp_min">> => 280.15},
                <<"name">> => <<"Sherwood">>,
                <<"sys">> =>
                    #{<<"country">> => <<"US">>,<<"id">> => 2277,
                      <<"message">> => 0.0045,<<"sunrise">> => 1509288445,
                      <<"sunset">> => 1509325325,<<"type">> => 1},
                <<"visibility">> => 9656,
                <<"weather">> =>
                    [#{<<"description">> => <<"mist">>,<<"icon">> => <<"50n">>,
                       <<"id">> => 701,<<"main">> => <<"Mist">>}],
                <<"wind">> => #{<<"deg">> => 170,<<"speed">> => 1.5}}.
2> 
