# What is this API?

This API is an interface for peptide HPLC retention data.

This API can be used for finding correlation in peptide sequences based on a peptide's [Bull and Breese](https://books.google.com/books?id=X9kNmgbgJjQC&pg=PA185&lpg=PA185&dq=bull+and+breese+values&source=bl&ots=MkabEcUw3i&sig=IyZ7JWUUur0LcKQgNduHn342K-c&hl=en&sa=X&ved=0ahUKEwiFyrzUie_PAhVJq1QKHW0TB5QQ6AEIGzAA#v=onepage&q=bull%20and%20breese%20values&f=false) value and predicted or real retention time in HPLC columns.

# How do I use this API?

Please see the ```README``` for set up instructions. If you already have the API running, great! See below for the available endpoints:


## REST End points


### ```POST /api/v1/retention/peptide/info```

    
  - Params:
    ```
        { peptide => $peptide }
    ```

  - Returned data structure:
    ```json
         {
             "retention_info" : {
                "peptide" : "K",
                "predicted_retention" : -2.1,
                "prediction_algorithm" : "hodges",
                "bullbreese" : 0.46,
                "length" : 1
             }
         }
    ```

  - example request:

     ```
         $ curl --data "peptide=K" http://0.0.0.0:5000/api/v1/retention/peptide/info
     ```

### ```POST /api/v1/retention/peptide/add```

    
  - Params:
    ```
        {
            peptide             => $peptide,
            retention_time      => $time,
            retention_algorithm => $algorithm,
        },
    ```

  - Returned data structure: ```HTTP status code```

  - example request:

     ```
         $ curl --data "peptide=K;retention_time=-2.1" http://0.0.0.0:5000/api/v1/retention/peptide/add
     ```


### ```POST /api/v1/correlate/bull_breese/peptide_length```

  - Params:
    ```
        { peptide_length => INT },
    ```

  - Returned data structure: 

     ```json
         {
             "correlation" : "-0.95"
         }
     ```

  - example request:

     ```
         $ curl --data "peptide_length=17" http://0.0.0.0:5000/api/v1/correlate/bull_breese/peptide_length
     ```

# Finding correlation data

If you want to correlate your dataset after you've compiled your data, run this script:

```
$ perl scripts/correlation --type $type
```

Where accepted types are: ```bull_breese_retention``` or ```peptide_length_retention``` which correlate the ```bull_breese``` values with the retention time or the length of the peptide to the retention time.

The correlation calculations are done with the Perl module: ```Statistics::Basic```

## Hint

If you find this API useful, but don't have a dedicated server for it, not to worry! Run this on an Raspberry Pi!