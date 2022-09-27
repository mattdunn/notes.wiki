## What is Snowflake?

- [What is Snowflake?](https://www.youtube.com/watch?v=xojAXXRo_S0)
- [Zero to Snowflake in 90 minutes](https://www.youtube.com/watch?v=FN_A4vrN3co)
- [Snowpipe: Load data fast, analyze even faster](https://www.youtube.com/watch?v=jKJTqfvwFOg)

- Data warehouse as a service 
- Separates data and compute 
  - Can run compute whilst data is being loaded 
- Configurable compute 
  - Multiple configurations possible, so users not competing for compute resources 
- Databases 
  - Ingestion 
    - Can be external S3 buckets 
    - Can also be internal stage 
      - Like a Snowflake-managed bucket 
    - Configured as a Stage 
  - Curation 
    - Load data from stage into database 
      - Requires a warehouse 
  - Calculation  
- Warehouses 
  - Warehouse is name for compute 
    - Pay for what is used 
    - Have sizes that can be changed 
    - Can be suspended automatically after inactivity 

- Tools 
  - snowsql 
    - Has put and get commands for interacting with snowflake-managed buckets 
  - Development sandbox 
    - To trial changes with full data set 
    - Clone 
  - Query semi-structured data 
    - ATTRIBUTES::make (from json data) 

  - Undrop database command 
  - Query data at a specific point in time 
    - AT (OFFSET ...) 
    - BEFORE STATEMENT => 'GUID' 

 ## Learning more

- Snowflake 
  - https://www.pluralsight.com/courses/snowflake-cloud-data-platform-getting-started 
  - https://www.pluralsight.com/courses/big-data-ldn-session-84 
  - https://www.pluralsight.com/courses/managing-enterprise-snowflake-data-platform 
  - https://www.pluralsight.com/courses/moving-data-snowflake 
  - https://www.pluralsight.com/courses/snowflake-architecture-overview-getting-started 
  - https://quickstarts.snowflake.com/  

- AWS Data processing 
  - https://www.pluralsight.com/paths/aws-big-data 
  - https://www.pluralsight.com/courses/processing-data-aws 
  - https://www.pluralsight.com/courses/aws-elastic-mapreduce-handling-data-analyzing 