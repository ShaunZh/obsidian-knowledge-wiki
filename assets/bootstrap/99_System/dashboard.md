# Dashboard

## Active topics
```dataview
TABLE status, updated
FROM "03_Topics" 
WHERE status = "active" 
SORT updated DESC
```


## Recent source pages
```dataview
TABLE updated, source_type
FROM "02_Sources"
SORT updated DESC
LIMIT 20
```


## Recent syntheses
```dataview
TABLE updated  
FROM "05_Syntheses"  
SORT updated DESC  
LIMIT 20
```
