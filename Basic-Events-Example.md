This sample demonstrates how to register a callback to receive Event messages from the DXL fabric. Once the the callback is registered, the sample sends a set number of Event messages to the fabric and waits for them all to be received by the callback.

The code for the sample is broken into two main sections.

### Register Callback to Receive Events
The first section is responsible for subscribing to a specific topic and registering an Event callback for any incoming messages on that topic.

    F = fun({message_in, {_Topic,Message,_}}) -> 
               io:format("Received Event:", Message#dxlmessage.payload) 
        end,
    dxlc:subscribe(Client, ?EVENT_TOPIC, F),

### Send Events
The second section sends a set amount of Event messages via the dxlc:send_event() function.

    [dxlc:send_event(Client, ?EVENT_TOPIC, <<Num>>) || Num <- lists:seq(1, 10)],

### Output