In bleve, the IndexMapping describes how to your data model should be indexed.

To get the default IndexMapping, simply call:

```go
NewIndexMapping()
```

IndexMappings contain DocumentMappings for each of the different types of documents you want to support.  Further, it contains a DefaultDocumentMapping that will be used for any type which does not have an explicit mapping.