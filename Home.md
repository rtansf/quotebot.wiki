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
   "acl_endpoint": '{ "program" : "all", "org_type" : 'bank" }'
}