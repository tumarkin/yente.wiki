*yente* accepts comma-separated and tab-separated files. They should have the following formats:

* A header row.
* One column called "name", listing the names of the entities.
* One column called "id", listing identifiers for the entities.
* All text should be standard English characters (ASCII), without any accents.

*yente* will output an error error when processing a file that indicates the line where an illegal character was found. If this occurs, edit the line and rerun the program.