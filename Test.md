```
SELECT * from fraud_score WHERE requested_amount NOT IN ('XXX','YYYY')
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

```
{
  "or" : [
      { "column" : "zip_code", 
        "operator" : "in", 
        "value" : ["88888", "99999"]
      }, 
      {
        "and" : [
            { "column" : "program", 
              "operator" : "=", 
              "value" : "xxx"
            },
            { "column" : "merchant_code", 
              "operator" : "=", 
              "value" : "yyy"
            }
        ]
     }
  ]
}
```

```
SELECT * FROM transactions 
   WHERE zip_code IN ('88888', '99999') OR program = 'xxx' AND merchant_code = 'yyy'
```


