```
SELECT requested_amount from fraud_score WHERE requested_amount NOT IN ('XXX','YYYY')
```

```
{
   "single" : { 
       "column" : "requested_amount",
       "operator" : "not in", 
       "value" : ["XXX', 'YYY] 
   }
}

```



