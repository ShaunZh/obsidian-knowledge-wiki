# 来源待处理列表  
  
```dataview  
TABLE source_type, created, status  
FROM "02_Sources"  
WHERE status != "processed"  
SORT created DESC
```
