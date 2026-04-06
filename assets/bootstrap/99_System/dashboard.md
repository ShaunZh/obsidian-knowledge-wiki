# 仪表盘

## 活跃主题
```dataview
TABLE status, updated
FROM "03_Topics" 
WHERE status = "active" 
SORT updated DESC
```


## 最近的来源页面
```dataview
TABLE updated, source_type
FROM "02_Sources"
SORT updated DESC
LIMIT 20
```


## 最近的综合笔记
```dataview
TABLE updated  
FROM "05_Syntheses"  
SORT updated DESC  
LIMIT 20
```
