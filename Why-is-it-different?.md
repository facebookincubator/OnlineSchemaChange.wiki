
Facebook's OnlineSchemaChange (aka OSC) isn't meant to replace all the existing solutions of online schema changes. Instead we implemented it to fill the missing pieces of existing approaches which are needed in Facebook.


## Consistency Check

In Facebook we treat data consistency more than anything else. A human written tool is always vulnerable to bugs. Make OSC being able to bail out before causing corruptions to existing data is very important and not supported in all existing online schema change tools. 

Apart from that, Facebook internally has a limited number of workloads compared to the ones existing in the MySQL community. Having data consistency check before bringing the new schema into production is also our way for being responsible for the data from community users who are using this tool. 


## More than just ALTER TABLE

The native `ALTER TABLE` has some limitations and cannot cover all the schema change scenarios. For example ignore the duplicates while adding unique indexes on InnoDB. We try to make OSC being able to cover all our daily schema change requests, so we implemented a superset of operations supported by MySQL server.


## Optimized for catchup 

For write intensive workload, it's very important for OSC to replay the changes faster than the incoming request rate. Otherwise the shadow will always fall behind the one in use. We use a grouping logic during replay stage to speed up the catchup. For certain workloads OSC is able to replay changes 4x faster than the replication stream because of the optimization which make schema change for heavily written tables possible.
