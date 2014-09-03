In bleve, the IndexMapping describes how to your data model should be indexed.

## Default IndexMapping

To get the default IndexMapping, simply call:

```go
indexMapping := NewIndexMapping()
```

IndexMappings contain DocumentMappings for each of the different types of documents you want to support.  Further, it contains a DefaultDocumentMapping that will be used for any type which does not have an explicit mapping.

## Document Type

How does bleve know what type a document is?

1.  If your object implements the interface `bleve.Classifier` then bleve will use string returned by its `Type()` method.
2.  The IndexMapping has a setting called `TypeField`.  You can set this to any document path, and if the value at that path is a string, that value will be used as the typed field.  If you did not customize this setting the default is set to "_type".
3.  If no type can be determined from 1 or 2, the type is set to the IndexMapping's `DefaultType`.  If you did not customize this setting the default is set to "_default".