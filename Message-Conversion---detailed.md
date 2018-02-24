#### Introduction
Data transformation is one of the fundamental features of any microservices architecture. In Spring Cloud Stream, such data is represented through Spring Message. 

At various points of the `Message` flow, a `Messages` object may need to be transformed (converted). This is required for two reasons:
1. To convert incoming `Message` objects from the wire format to match the signature of the application-provided `Message` handler and its operation.
2. To convert outgoing `Message` objects to the signature of the next `Message` handler (in the event there is some internal flow) or to the wire format.

The wire format is typically `byte[]` and is governed by the binder.

In Spring Cloud Stream Message, transformation is done through `org.springframework.messaging.converter.MessageConverter`.

#### Summary
This summary (in steps with details to follow) shows a typical `Message` flow and the transformation(s) it goes through described using a `Processor` stereotype which is both consumer and producer of `Message` objects:

1. Receive Spring Message in wire format 
2. Inject [conditionally] _input_ `contentType` header into Spring Message 
3. Convert Spring Message to the signature of the application supplied MessageHandler method
4. Invoke application supplied MessageHandler 
5. Convert MessageHandler's return value back to Spring Message 
6. Inject [conditionally] _output_ `contentType` header into Spring Message 
7. Convert Spring Message back to wire format 

While the above steps describe major state changes, some of them are optional. So, to better understand let's look at each step in detail.

#### Details

1. The incoming `Message` is received by the binder and sent to an internal input channel (for example, `Processor.INPUT`) in the wire format - payload is always represented as `byte[]`. 
2. The internal input channel is pre-configured with a channel interceptor that injects the incoming `Message` with the `contentType` header if and only if the incoming `Message` does not already have a `contentType` header set. This is required to ensure that, if needed, downstream `Message `conversion can take `contentType` into consideration (more on this later). The injected `contentType` comes from the content type set per individual destination binding, with `application/json` being the default content type. <br>
For example, `spring.cloud.stream.bindings.myInput.contentType=text/plain` sets the content type to `text/plain` for the `myInput` destination binding. This means that every incoming `Message` is injected with the `contentType=text/plain` `Message` header unless the `Message` already contains a `contentType` header. In other words, header-provided `contentType` supersedes binding `contentType`. 
3. Now, with the help of `HandlerMethodArgumentResolvers` and preconfigured or user-provided `MessageConverters`, the incoming `Message` is converted to fit the signature of the application-provided `Message` handler method (for example, `public Text process(Foo foo){..}`). Such handler methods are typically annotated with one of `@StreamListener`, `@ServiceActivator`, `@Transformer`, and others. Of course, if such a method takes `Message` as its input argument, no conversion is performed. This is where `contentType` may be required by some of the  `MessageConverters`, and action in step 2 guarantees that such a message always has it available through the `contentType` header.
4. A handler method is invoked and, upon success, the process of creating an outgoing Message from the return value of the handler method begins (assumes non-void handler method).
5. The value returned by the handler method is converted back into Spring `Message` if and only if the return value is not already a `Message`. This means that a new Spring `Message` with a payload returned by the handler method is created. The incoming Message's headers are copied into a new outgoing `Message`, stripping away any header identified by `SpringIntegrationProperties.messageHandlerNotPropagatedHeaders`. By default, there is only one header set in `SpringIntegrationProperties.messageHandlerNotPropagatedHeaders`, and that is `contentType`. This means that the new outgoing Message is created with no `contentType` header set. This is to ensure that the `contentType` can evolve with application-level transformation of the actual data. Let's look at the three possible scenarios in more detail:
   - ***The handler method returned a Message with `contentType` header***. The headers-set `contentType` is used to convert a `Message` back to the wire format. The set `contentType` header is retained in the outgoing Message.
   - ***The handler method returned a Message without `contentType` header***. This means that the binding `contentType` is used to convert the `Message` back to the wire format, but the outgoing Message does NOT have any `contentType` header set.
   - ***The handler method returned non-Message - POJO***. This means that the binding `contentType` is used to convert the `Message` back to the wire format, but the outgoing Message does NOT have any `contentType` header set.

NOTE: explain the behavior change for typeless handlers such as:
`handle(Message<?> message)` vs `handle(Message<byte[]> message)` OR
`handle(Object val)` vs `handle(byte[] val)` (edited)

NOTE: explain `spring.cloud.stream.bindings.input/output.contentType` and `spring.cloud.stream.default.contentType` and their relationship to the in/out interceptors as well as the default content type which affects both interceptors. However output message will ONLY have content type set in header IF user set it manually. Nothing is propagated between input/output

NOTE: cover the fact that MessageConverter.toMessage could be used to set `contentType`. Ofter used to communicate additional information via `contentType` attributes (e.g., contentType="foo/bar;name=oleg"
