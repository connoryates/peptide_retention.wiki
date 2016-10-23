This app currently uses ```Postgres 9.6``` for all data storage. The schema file is located in ```db/schema.sql```.

The seed data is not available through this repo, you must either provide your own seed data or contact connor.t.yates@gmail.com to request a seed file

# ORM

This app uses a neat tool called [Mesoderm](http://search.cpan.org/~gbarr/Mesoderm-0.121140/lib/Mesoderm.pm) to automatically build the Object Relational Mapper from a supplied ```DBI``` connection. ```Mesoderm``` is a thin layer on top of ```DBIx::Class::Schema``` that delegates all ```DBIx::Class::ResultSet``` functionality to your supplied ```Schema``` package. Run the script:

```
perl dev-bin/scaffold.pl
```

And the ```Moose``` role ```_scaffold.pm``` will be auto generated in the folder and with the package name space supplied in the script