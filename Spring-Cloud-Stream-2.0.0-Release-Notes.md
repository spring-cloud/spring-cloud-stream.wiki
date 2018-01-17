## Key Features

- Polling Consumer 
- Micrometer

## Notable changes, enhancements and improvements

### Content Type

- Default Content type is set to ```application/json``` which needs to be taken into consideration when migrating 1.3 application and/or operating in the mixed mode (i.e., 1.3 producer -> 2.0 consumer).
- Messages with textual payloads and `contentType` set to `text/*` or `*/json` will be converted to Message<String> to maintain the behavioral compatibility with previous version of the framework. It will still be converted to an appropriate handler type by argument resolvers if not String essentially resulting in secondary conversion which is not necessary for most of the cases. We are considering a flag to override this behavior to avoid secondary conversion.

### Partitioning

- Note about `partitionKeyExtractorClass` deprecation in favor of Spring configured beans
- `partitionCount` must be accompanied by 'partitionKeyExtractor' otherwise it's an error