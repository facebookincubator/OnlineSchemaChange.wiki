Best Practice

## Manage Your Schema using Source Control 

`OSC` relies on a file containing `CREATE TABLE` to run the schema change. The major benefit you get from this is you can now manage all your table schemas as separate files in source control repository. By doing this, you get following advantages for free:

* schema history
* diff review for schema change
* keep schema and code versions in sync. 

