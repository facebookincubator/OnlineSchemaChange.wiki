## Make Sure OSC is Compatible with Your Setup

Though fully tested, we don't have enough resources to cover all OS/MySQL combinations. Also there are many forks of MySQL that may or may not act in different ways from the vanilla MySQL server. It's always recommended to run integration tests before running `OSC` against your production instances. If possible, run `OSC` against in your test environments with some real data to make sure it won't break things.

## Be Careful When Running against a Table without PK/UK
Because it's impossible to do efficient chunking if there's no existing PK/UK on the table, osc will always result in a full table dump and reload. Which will cause 2 big transaction being open. This may cause trouble if your workload has some very hot rows. A long opened transaction will result in lots of row recreation inside InnoDB and hurt the performance.

So keep a close eye on this kind of operation if you choose to run OSC against a table without PK/UK.

## Manage Your Schema via Source Control 

`OSC` relies on a file containing `CREATE TABLE` to run the schema change. The major benefit you get from this is you can now manage all your table schemas as separate files in source control repository. By doing this, you get following advantages for free:

* schema history
* diff review for schema change
* keep schema and code versions in sync. 


## Run OSC on MyRocks


## Pro Tips

* If you're running schema change for MyRocks tables, `--fast-index-recreation` is recommended

