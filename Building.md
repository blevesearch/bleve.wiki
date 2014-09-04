The core of bleve can be built without any C/C++ libraries.  This means you can get and use bleve with:

    go get github.com/couchbaselabs/bleve/...

However, some of the more advanced functionality depends on C/C++ libraries.  The code using these libraries can be enabled by specifying the correct build tag.

In general, bleve expects these libraries to be built and installed in the standard system locations.  If not, it is up to you to set the appropriate CGO_... environment variables so that the libraries and headers can be found.

## leveldb

https://code.google.com/p/leveldb/

## icu

http://site.icu-project.org/

## libstemmer

http://snowball.tartarus.org/download.php

## cld2

https://code.google.com/p/cld2/