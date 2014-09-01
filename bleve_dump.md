The bleve_dump utility allows you to dump out part of all of a bleve index.

* -docID - dump all the rows pertaining to the single specified document
* -fields - dump the field names and field ids in the index
* -index - path to the index to dump
* -mapping - print a JSON serialization of the index mapping

If none of these alternate modes have been specified it will dump all rows in the index.