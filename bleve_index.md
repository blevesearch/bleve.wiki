The bleve_index utility takes one or more files or directories and adds them to the specified index.

Document IDs are generated based on the filename.  By default the direction portion and extension are stripped off.  For example, indexing `../data/file.json` would index the contents with the document ID `file`.

* -index - the path to the index
* -keepDir - keep the directory portion of the file name
* -keepExt - keep the extension portion of the file name