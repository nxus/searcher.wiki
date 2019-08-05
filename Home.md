# Reindexing for incompatible mapping changes

Assuming your index is `searcher` (default), and running on localhost:9200 (otherwise replace `:9200/` below with remote host). These examples use [HTTPie](https://httpie.org/) for the `http` cmdline, `curl` would work too.

1. Check the number of indexed docs

```
http get :9200/searcher/_count
```
Response:
```
{
    "_shards": {
        "failed": 0, 
        "skipped": 0, 
        "successful": 2, 
        "total": 2
    }, 
    "count": 5835
}
```

2. Copy the index to a backup location
```
http post :9200/_reindex <<EOF
{
  "source": {"index": "searcher"},
  "dest": {"index": "backup_searcher"}
}
EOF
```
Responds like:
```

{
    "batches": 6, 
    "created": 5835, 
    "deleted": 0, 
    "failures": [], 
    "noops": 0, 
    "requests_per_second": -1.0, 
    "retries": {
        "bulk": 0, 
        "search": 0
    }, 
    "throttled_millis": 0, 
    "throttled_until_millis": 0, 
    "timed_out": false, 
    "took": 6891, 
    "total": 5835, 
    "updated": 0, 
    "version_conflicts": 0
}
```
Confirm that `created` and `failures` looks sane.

3. Remove the index
```
http delete :9200/searcher
```

4. Create the index with the new mapping - either letting searcher do this based on nxusrc on application startup, or manually:
```
http put :9200/searcher <<EOF
{
  "settings": {"analysis": <<ANALYSIS BLOCK FROM NXUSRC>>},
  "mappings": <<MAPPINGS BLOCK FROM NXUSRC>>
}
EOF
```
5. Reindex docs from backup index:
```
http post :9200/_reindex <<EOF
{
  "source": {"index": "backup_searcher"},
  "dest": {"index": "searcher"}
}
EOF
```
6. Remove the backup index after confirming data looks good:
```
http delete :9200/backup_searcher
```