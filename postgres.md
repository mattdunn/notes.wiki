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
- table size [and other sizes e.g. index](https://www.postgresqltutorial.com/postgresql-database-indexes-table-size/)
  <pre>
  SELECT pg_size_pretty (pg_relation_size('table_name'));
  </pre>
- CSV
    - export
      <pre>
      \copy (select id from accounts) To '/tmp/accounts.csv' WITH CSV
      </pre>
    - import
      <pre>
      CREATE TABLE more_accounts (
        id       uuid
      );
      \copy more_accounts FROM '/tmp/accounts.csv'
      </pre>
- analysing query plan
    - simple method
      <pre>
      EXPLAIN ANALYZE ...
      </pre>
    - for visualising, [paste results of the following here](https://tatiyants.com/pev/#/plans/new)
      <pre>
      EXPLAIN (ANALYZE, COSTS, VERBOSE, BUFFERS, FORMAT JSON) ...
      </pre>
-  variables
    - setting
      <pre>
      \set column_name 'a_column' 
      </pre>
    - using unquoted
      <pre>
      select :column_name variable from table
      </pre>
    - using quoted
      <pre>
      select :'column_name' variable from table
      </pre>
- query across databases
    - using [db_link](https://stackoverflow.com/questions/46324/possible-to-perform-cross-database-queries-with-postgresql#answer-27054140)