```
{
   "rep_name": "fraud_score",
   "endpoint": "/fraud_score",
   "category": "fraud",
   "display_name": "Fraud Score",
   "description": "Transaction Fraud Score Report",
   "maxrows": 2000,
   "csv_download": false,
   "columns": [
     {
       "column_name": "program",
       "column_type": "string",
       "display_name": "Program",
       "description": "Program",
       "filterable": true,
       "return_by_default": true,
       "pii": true,
       "custom_column_name": "",
       "acl" : {}
     },
     {
       "column_name": "amount",
       "column_type": "float",
       "display_name": "Amount",
       "description": "Transaction Amount",
       "filterable": true,
       "return_by_default": true,
       "pii": false,
       "custom_column_name": "",
       "acl" : { "org_type" : ["Internal, Bank"] }
     }
     ...
   ]
   "default_filter": '
        {"single": {"column": "program", "operator": "=", "value": "test_program"}}
   ',
   "data_getter_type": "SQL",
   "data_getter_data_source": "ATHENA",
   "data_getter_template": "SELECT @columns@ FROM @env@.fraud_score @where@",
   "acl_endpoint": '{ "supplements" : ["fraudstream"] }'
}
```

```
MQT_3DS_1:
    display_name: Requested amount is less than X and there were 0 auths in the last hour
    description: Exempt if requested amount is less than X and there were 0 auths in the last hour
    logic: 'acsRequest.request_amount < :request_amount: and stats3DS.auth_count_last_1_hour = 0'
    owner_prg_short_code: marqeta
    tags: '{"is_3ds_rule" : true, "exemption_code" : "amount_no_auths"}'
    params:
        - param_name: request_amount
          display_name: Request Amount
          description: The transacted amount
          param_type: float
```