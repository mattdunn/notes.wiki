- connecting
<pre>
psql -d DATABASE_NAME -h HOST_NAME -U USER_NAME
</pre>
- create index without locking
<pre>
create index CONCURRENTLY "index_tablename_on_column"
on tablename using btree (column);
</pre>
- fast row count estimate
<pre>
SELECT reltuples AS estimate FROM pg_class WHERE relname = 'table_name';
</pre>
- table size
<pre>
SELECT pg_size_pretty (pg_relation_size('table_name'));
</pre>
[other sizes e.g. index](https://www.postgresqltutorial.com/postgresql-database-indexes-table-size/)
