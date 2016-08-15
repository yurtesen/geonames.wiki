The geonames package code targets optimal performance. Any suggestions on further improving the performance is welcome.

# Import Performance

The import function utilizes a custom query builder to efficiently insert/update rows in the database. The tables are created with minimal indices for improving first import. Additional indices which are added will effect the consequtive import actions which will update or refresh the table contents.

# Query Performance

Please see the phpdoc text of the model files for hints about indices to use. If you are using a function which is not fast, please see the phpdoc text of the function you are using, you may find some hints about improving the performance.

Since the package only create a basic set of indices, ultimately you will need to create additional indices depending on your usage patterns. Otherwise expect full table scans and terrible performance when querying the database.