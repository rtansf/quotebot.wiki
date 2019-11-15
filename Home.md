```
{
   "rep_name": "fraud_score",
   "category": "fraud",
   "display_name": "Fraud Score",
   "description": "Transaction Fraud Score Report",
   "endpoint": "/fraud_score",
   "maxrows": 2000,
   "csv_download": false,
   "default_filter": '''
        {"single": {"column": "program", "operator": "=", "value": "test_program"}}
   ''',
   "data_getter_type": "SQL",
   "data_getter_data_source": "ATHENA",
   "data_getter_template": "SELECT @columns@ FROM @env@.fraud_score @where@",
   "acl_endpoint": "{}",
   "acl_columns": "{}",
   "columns": [
     {
       "column_name": "acting_user_token",
       "column_type": "string",
       "display_name": "Acting User Token",
       "description": "Acting User Token",
       "filterable": true,
       "return_by_default": true,
       "pii": true,
       "custom_column_name": ""
     },
     {
       "column_name": "amount",
       "column_type": "float",
       "display_name": "Amount",
       "description": "Transaction Amount",
       "filterable": true,
       "return_by_default": true,
       "pii": false,
       "custom_column_name": ""
     }
     ...
}