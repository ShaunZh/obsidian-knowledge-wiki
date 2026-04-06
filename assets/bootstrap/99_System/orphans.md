
# Orphans  
```dataview  
LIST  
FROM ""  
WHERE length(file.inlinks) = 0  
AND file.path != this.file.path
```
