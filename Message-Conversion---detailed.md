#### Summary
Below is the summary (in steps with details to follow) of a typical Message flow and the transformation(s) it goes through described using a _Processor_ stereotype which is both _consumer_ and _producer_ of Messages:

1. _***Receive Spring Message in wire format***_ - payload is byte[]
2. _***Inject 'contentType' header into Spring Message***_ 
3. _***Convert Spring Message to the signature of the application supplied MessageHandler***_
4. _***Invoke application supplied MessageHandler***_ 
5. _***Convert MessageHandler's return value to Spring Message***_ 
6. _***Convert Spring Message back to wire format***_ 
7. _***Strip outgoing Message off 'contentType' header***_

While the above steps describe major state changes some of them are optional. So to better understand let's look at each an every step in details

#### Details

1. The message is received by the binder and sent to an internal input channel (e.g., `Processor.INPUT`) in the _wire format_ - payload is ***always*** represented as `byte[]`. 
2. The internal input channel is pre-configured with channel interceptor which injects the incoming Message with the `contentType` header ***if and only if*** the incoming Message doesn't already have a `contentType` header set. This is required to ensure that downstream Message conversion can take `contentType` into consideration if needed(more on this later). The injected `contentType` comes from the content type set per individual destination binding with `application/json` being the ***default content type***. <br>
For example, `spring.cloud.stream.bindings.myInput.contentType=foo/bar` sets the content type `foo/bar` for `myInput` destination binding. This means that any incoming Message will be injected with `contentType=foo/bar` Message header unless such Message already contained `contentType` header. In other words _"header provided `contentType` supersedes binding `contentType`"_. 