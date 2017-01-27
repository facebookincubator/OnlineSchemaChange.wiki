## Make Sure OSC is Compatible with Your Environment

Though fully tested, we don't have enough resources to cover all OS/MySQL combinations. Also there are many forks of MySQL that may or may not act in different ways from the vanilla MySQL server. It's always recommended to run integration tests before running `OSC` against your production instances. If possible, run `OSC` against in your test environments with some real data to make sure it won't break things.

## Manage Your Schema using Source Control 

`OSC` relies on a file containing `CREATE TABLE` to run the schema change. The major benefit you get from this is you can now manage all your table schemas as separate files in source control repository. By doing this, you get following advantages for free:

* schema history
* diff review for schema change
* keep schema and code versions in sync. 

