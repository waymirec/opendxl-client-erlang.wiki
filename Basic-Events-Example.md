This sample demonstrates how to register a callback to receive Event messages from the DXL fabric. Once the the callback is registered, the sample sends a set number of Event messages to the fabric and waits for them all to be received by the callback.

The code for the sample is broken into two main sections.

### Subscribe/Register
The first section is responsible for subscribing to a specific topic and registering a callback for any messages that come in for that topic.

    {ok, Config} = dxl_client_conf:read_from_file("/Users/cwaymire/dxlclient.config"),
    F = fun({message_in, {_Topic,Message,_}}) ->
           IntVal = list_to_integer(binary_to_list(Message#dxlmessage.payload)),
           io:format("Received Event: ~p~n", [IntVal]) 
    end,
    dxlc:subscribe(Client, <<"/test/topic">>, F),

### Send Events
The second section sends a set amount of Event messages to the DXL fabric. It then waits for all of the events to be received by the EventCallback that was previously registered.

    Self = self(),
    F = fun(N) ->
            dxlc:send_event(Client, <<"/test/topic">>, list_to_binary(integer_to_list(Num))),
            Self ! ok
        end,
    lists:foreach(F, lists:seq(1, 10)),
    wait(10).

    wait(0) ->
        ok;

    wait(Count) ->
        receive
            _ -> wait(Count-1)
        end.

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
    4> F = fun({message_in, {_Topic,Message,_}}) ->
    4>                IntVal = list_to_integer(binary_to_list(Message#dxlmessage.payload)),
    4>                io:format("Received Event: ~p~n", [IntVal]) 
    4>         end.
    #Fun<erl_eval.6.99386804>
    5> dxlc:subscribe(Client, <<"/test/topic">>, F).
    {ok,#Ref<0.3496975687.4129816577.78992>}
    6> [dxlc:send_event(Client, <<"/test/topic">>, list_to_binary(integer_to_list(Num))) || Num <- lists:seq(1, 10)].
    [ok,ok,ok,ok,ok,ok,ok,ok,ok,ok]
    7> 
    Received Event: 1
    Received Event: 2
    Received Event: 3
    Received Event: 4
    Received Event: 5
    Received Event: 6
    Received Event: 7
    Received Event: 8
    Received Event: 9
    Received Event: 10
    7> 
