This sample demonstrates how to register a DXL service to receive Request messages and send Response messages back to an invoking DxlClient.

The code for the sample is broken into two main sections.

### Register Service
The first section is responsible for creating a Request callback that will be invoked for a specific topic associated with the service. The callback will send back a Response message with a payload of pong for any Request messages that are received.

It then creates a service_registration() record that defines the service and maps topics to callback functions. Finally the service is registered with the fabric by calling the dxlc:register_service function.

    Fun = fun({message_in, {_, Msg, Client}}) -> 
        io:format("Service received request payload: ~p~n.", [Msg#dxlmessage.payload]),
        dxlc:send_response(Client, Msg, <<"pong">>) 
    end,
    Service = #service_registration{type = <<"myService">>, topics = [{?SERVICE_TOPIC, Fun}]},
    {ok, ServiceId} = dxlc:register_service(C, Service),

### Invoke Service
The second section sends a Request message to the service that contains a payload of ping via dxlc:send_request.

The payloads of the Request and Response messages are printed.

    Response = dxlc:send_request(C, ?SERVICE_TOPIC, <<"ping">>),
    case Response of 
        #dxlmessage{type = response} ->
            io:format("Client received response payload: ~p~n.", [Response#dxlmessage.payload]);
        #dxlmessage{type = error, error_code = ErrCode, error_message = ErrMsg} ->
            io:format("Client received error response: ~p (~p)~n.", [ErrMsg, ErrCode])
    end,    