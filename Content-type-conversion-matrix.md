#### Introduction
This page documents the expectation one must have when producing and consuming messages via Spring Cloud Stream
channel-based binders (i.e., Kafka, Rabbit)

### Assumptions and expectations
- The payloads of messages "on-the-wire" is represented as `byte[]` while "in-binder/in-jvm" it could be anything. 
  - _toMessage(..)_ -> `byte[]`
  - _fromMessage(..)_ -> `<?>` (specific to the nature of given _MessageConverter_)
- Binders perform _serialization_ (producer) and _deserialization_ (consumer) of payload from/to `byte[]` utilizing _MessageConverters_.
- There are 6 _MessageConverters_ configured by default (see below - in order):
   - TupleJsonMessageConverter - converts to/from Spring Tuple
   - ByteArrayMessageConverter - tbd
   - ObjectStringMessageConverter - tbd
   - JavaSerializationMessageConverter (DEPRECATED) - tbd
   - KryoMessageConverter (DEPRECATED) - tbd
   - JsonUnmarshallingMessageConverter - tbd
 
### Supported Content-Types
Below is the list of _content types_ supported by the provided _MessageConverters_

- _application/json_
- _application/x-java-object_ (must contain `type` attribute with FQN of the actual type: `application/x-java-object; type=foo.bar.MyClass`)
- _application/x-java-serialized-object_
- _application/x-spring-tuple_
