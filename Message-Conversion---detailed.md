#### Introduction
Data transformation is one of the fundamental features of any Microservices architecture. In Spring Cloud Stream such data is represented via Spring Message. 

At various points of the Message flow a Messages may need to be transformed (converted). This is required for the following _two reasons_:
1. To convert ***incoming*** Messages from the _wire format_ to match the signature of the application provided Message Handler and its operation.
2. To convert ***outgoing*** Message to the signature of the next Message Handler (in the event there is some internal flow) or to the _wire format_.

The _wire format_ is typically `byte[]` and is governed by the binder..

In Spring Cloud Stream Message transformation is done via `org.springframework.messaging.converter.MessageConverter`.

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

1. The _incoming_ Message is received by the binder and sent to an internal input channel (e.g., `Processor.INPUT`) in the _wire format_ - payload is ***always*** represented as `byte[]`. 
2. The internal input channel is pre-configured with channel interceptor which injects the _incoming_ Message with the `contentType` header ***if and only if*** the _incoming_ Message doesn't already have a `contentType` header set. This is required to ensure that downstream Message conversion can take `contentType` into consideration if needed(more on this later). The injected `contentType` comes from the content type set per individual destination binding with `application/json` being the ***default content type***. <br>
For example, `spring.cloud.stream.bindings.myInput.contentType=foo/bar` sets the content type `foo/bar` for `myInput` destination binding. This means that every _incoming_ Message will be injected with the `contentType=foo/bar` Message header unless such Message already contained `contentType` header. In other words _"header provided `contentType` supersedes binding `contentType`"_. 
3. Now, with the help of `HandlerMethodArgumentResolvers` and preconfigured and/or user provided `MessageConverters` the _incoming_ Message is converted to fit the signature of the application provided Message handler method (e.g., `public Foo process(Bar bar){..}`). Such handler method(s) are typically annotated with one of `@StreamListener`, `@ServiceActivator`, `@Transformer` etc. Of course if such method takes Message as its input argument no conversion will be performed. This is where `contentType` may be required by some of the  `MessageConverters` and action in step-2 guarantees that such message ***always*** has it available via `contentType` header.
4. Handler method is invoked and upon success the process of creating an _outgoing_ Message from the return value of the handler method begins.
5. The value returned by the handler method is converted back into Spring Message ***if and only if*** the return value is not already a Message. This means that a new Spring Message with payload returned by the handler method is created. The _incoming_ Message's headers are copied into a new outgoing Message stripping away any header identified by `SpringIntegrationProperties.messageHandlerNotPropagatedHeaders` (more on that later). By default there is only one header set in `SpringIntegrationProperties.messageHandlerNotPropagatedHeaders` and that is `contentType`. This means that the new _outgoing_ Message will be created with no `contentType` header set. _Why is this so?_ This is to ensure that the `contentType` can evolve with application level transformation of the actual data. Let's look at the three possible scenarios in more details:
   - ***The handler method returned a Message with `contentType` header***. - The headers set `contentType` is used to convert Message back to the wire format. The set `contentType` header is ***retained*** in the outgoing Message.
   - ***The handler method returned a Message without `contentType` header***. This means that the binding `contentType` will be used to convert Message back to the wire format but the outgoing Message will NOT have any `contentType` header set.
   - ***The handler method returned non-Message - POJO***. This means that the binding `contentType` will be used to convert Message back to the wire format but the outgoing Message will NOT have any `contentType` header set.