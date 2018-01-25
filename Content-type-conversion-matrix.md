#### Introduction
This page documents the expectation one must have when producing and consuming messages via Spring Cloud Stream
channel-based binders (i.e., Kafka, Rabbit)

### Assumptions and expectations
- The payloads of messages "on-the-wire" is represented as `byte[]` while "in-binder/in-jvm" it could be anything. 
  - _toMessage(..)_ - `<T> -> byte[]` 
  - _fromMessage(..)_ - `byte[] -> <T>` 
- Binders perform _serialization_ (producer) and _deserialization_ (consumer) of payload to/from `byte[]` utilizing _MessageConverters_.
- Default content-type is _application/json_
- Content-type can be set per binding or as Message header
    - ```--spring.cloud.stream.default.contentType=``` - default binding
    - ```--spring.cloud.stream.bindings.<bindingName>.contentType=``` - per-binding name
- Content-type set as Message header takes precedence over content-type set per binding
- Content-type headers are ***NOT*** propagated to preserve flexibility of (re)setting in/out content-type at the handler level (via MessageHeaders) or binding level.

### Supported Content-Types
Below is the list of _content types_ supported by the provided _MessageConverters_

- _application/json_
_application/octet-stream_
- _application/x-java-object_ (must contain `type` attribute with FQN of the actual type: `application/x-java-object; type=foo.bar.MyClass`) - ***DEPRECATED***
- _application/x-java-serialized-object_ - ***DEPRECATED***
- _application/x-spring-tuple_ - ***DEPRECATED***

| Inbound content-type                | Supported Handler argument type (all handlers support `Message<T>` as an argument type where `T` is the type)         | Outbound content-type  | MessageConverter |
| :--------------------------------   |:--------------------------------------:|----------------------: |:---------------- |
| -                                   | byte[], String, POJO (json friendly)   | application/json       |ApplicationJsonMessageConverter|
| application/json                    | byte[], String, POJO (json friendly)   | application/json       |ApplicationJsonMessageConverter|
| text/*                              | byte[], String                         | text/* .               |ObjectStringMessageConverter|
| application/x-java-object           | byte[], POJO (Kryo)                    | text/* .               |
| application/x-java-serialized-object| byte[], POJO                           | application/x-java-serialized-object|
|application/octet-stream             | byte[]                                 |application/octet-stream|




