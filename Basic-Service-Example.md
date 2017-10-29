This sample demonstrates how to register a DXL service to receive Request messages and send Response messages back to an invoking DxlClient.

The code for the sample is broken into two main sections.

### Register Service
The first section is responsible for creating a Request callback that will be invoked for a specific topic associated with the service. The callback will send back a Response message with a payload of pong for any Request messages that are received.

It then creates a service_registration() record that defines the service and maps topics to callback functions. Finally the service is registered with the fabric by calling the dxlc:register_service function.

    Fun = fun({message_in, {_, Msg, Client}}) -> 
        io:format("Service received request payload: ~p~n.", [Msg#dxlmessage.payload]),
        dxlc:send_response(Client, Msg, <<"pong">>) 
    end,
    Service = #service_registration{type = <<"myService">>, topics = [{<<"/my/service/topic">>, Fun}]},
    {ok, ServiceId} = dxlc:register_service(Client, Service),

### Invoke Service
The second section sends a Request message to the service that contains a payload of ping via dxlc:send_request.

The payloads of the Request and Response messages are printed.

    Response = dxlc:send_request(Client, <<"/my/service/topic">>, <<"ping">>),
    case Response of 
        #dxlmessage{type = response} ->
            io:format("Client received response payload: ~p~n.", [Response#dxlmessage.payload]);
        #dxlmessage{type = error, error_code = ErrCode, error_message = ErrMsg} ->
            io:format("Client received error response: ~p (~p)~n.", [ErrMsg, ErrCode])
    end,    

### Output
    C02VCDMNHTD6:opendxl-client-erlang cwaymire$ rebar3 shell
    ===> Verifying dependencies...
    ===> Compiling dxlclient
    Erlang/OTP 20 [erts-9.1.2] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:0] [hipe] [kernel-poll:false] [dtrace]

    Eshell V9.1.2  (abort with ^G)
    1> rr(dxlc).
    [dxlmessage,service_registration,state]
    2> {ok, Config} = dxl_client_conf:read_from_file("/Users/cwaymire/dxlclient.config").
    {ok,[{client_id,<<"erl_dxlclient1">>},
        {brokers,[{"10.84.132.87",8883}]},
        {keepalive,600},
        {ssl,[{cacertfile,<<"/Users/cwaymire/mcafee/keystore/ca-broker.crt">>},
            {certfile,<<"/Users/cwaymire/mcafee/keystore/broker.crt">>},
            {keyfile,<<"/Users/cwaymire/mcafee/keystore/broker.key">>}]},
        {reconnect,{1,30,3}},
        {logger,{lager,info}},
        auto_resub]}
    3> {ok, Client} = dxlc:start(Config).
    {ok,<0.190.0>}
    4> Fun = fun({message_in, {_, Msg, Client}}) -> 
    4>     io:format("Service received request payload: ~p~n.", [Msg#dxlmessage.payload]),
    4>     dxlc:send_response(Client, Msg, <<"pong">>) 
    4> end.
    #Fun<erl_eval.6.99386804>
    5> Service = #service_registration{type = <<"myService">>, topics = [{<<"/my/service/topic">>, Fun}]}.
    #service_registration{type = <<"myService">>,metadata = #{},
                          topics = [{<<"/my/service/topic">>,
                                     #Fun<erl_eval.6.99386804>}],
                          ttl = 60}
    6> {ok, ServiceId} = dxlc:register_service(Client, Service).
    {ok,<<"7d8174ae-6ba8-4372-86bb-97410e60b1de">>}
    7> Response = dxlc:send_request(Client, <<"/my/service/topic">>, <<"ping">>).
    Service received request payload: <<"ping">>.
    #dxlmessage{type = response,
                message_id = <<"d730be8c-915b-436c-8a7a-f062a43a3126">>,
                src_client_id = <<"erl_dxlclient1">>,
                src_broker_id = <<"{bba830c4-826d-11e7-1280-08002731ae47}">>,
                broker_ids = [],client_ids = [],payload = <<"pong">>,
                other_fields = [],src_tenant_id = <<>>,dst_tenant_ids = [],
                reply_to_topic = <<>>,
                request_message_id = <<"03333db9-9daf-406d-ac43-b015c2ce2a43">>,
                error_code = 0,error_message = <<>>,
                service_id = <<"7d8174ae-6ba8-4372-86bb-97410e60b1de">>}
    8> case Response of 
    8>     #dxlmessage{type = response} ->
    8>         io:format("Client received response payload: ~p~n.", [Response#dxlmessage.payload]);
    8>     #dxlmessage{type = error, error_code = ErrCode, error_message = ErrMsg} ->
    8>         io:format("Client received error response: ~p (~p)~n.", [ErrMsg, ErrCode])
    8> end.
    Client received response payload: <<"pong">>.
    ok
    9> 

