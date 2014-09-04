## Package Structure

bleve is organized into a large number of sub-packages.  The top-level package is designed in such a way that many applications may only ever need to import that one package.  However, advanced applications, particularly those interested in extending the core capabilities of bleve can import and work with the lower-level packages.

### Analysis 

The analysis package contains all of the code related to analyzed text.  Generally this package is independent of everything else.  Should not depend on the index or search packages.

### Index

The index package contains all of the code related to putting bits on disk in such a way to facilitate searching later.

### HTTP

An optional set of HTTP handler which expose bleve functionality over HTTP/JSON.

#### Store
The store package defines an general KV store interface.  This interface allows index implementations to plug in alternative KV stores easily.

#### upside_down
The upside_down package is the inverted index implementation.  It can use any Store implementation.  This has all of the details around how individual rows are encoded.

### Search

The search package contains all of the code to implement search functionality.  Depends on the interfaces exposed by the Index package, but should not depend on any of its implementation details.

### Utils

This package contains all of the command-line utilities.