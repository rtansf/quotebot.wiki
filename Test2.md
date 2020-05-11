|  Column |  Type | Required for KYB | Notes |
|---|---|---|---|
|  BeneficialOwnerFirstName | String  | Yes | |
|  BeneficialOwnerMiddleName | String  | No | |
|  BeneficialOwnerLastName |  String | Yes | |
|  BeneficialOwnerTitle |  String | No | |
|  BeneficialOwnerHomeAddress |  String | Yes | |
|  BeneficialOwnerCity |  String | Yes | |
|  BeneficialOwnerState |  String | Yes | |
|  BeneficialOwnerZip|  String | Yes | |
|  BeneficialOwnerPhone |  String | No | | 
|  BeneficialOwnerSSN |  String | Yes | Encrypted at rest |
|  BeneficialOwnerDOB |  Date | Yes | |
|  AttesterName |  String | Yes | |
|  AttesterTitle |  String | Yes | |
|  AttestationConsent |  Boolean | Yes | |
|  AttestationDate |  Timestamp | Yes | |

**Request:**
```
{
  "business_token" : "<string>",
  "token" : "<string>"
}
```
Example:
```
{
  "business_token" : "business_test",
  "token" : "kyb_test"
}
```

**Response:**
```
{
  "token": "<string>",
  "business_token": "<string>,
  "status": "<SUCCESS, FAILURE or PENDING>",
  "results": [
    {
      "component": "<BUSINESS,PROPRIETOR,BENEFICIAL_OWNER1..4>",
      "reference_id": "<string",
      "outcome": "<SUCCESS, FAILURE or PENDING>",
      "outcome_reasons": [
        "<string",
        ....
      ],
    },
    ....
  ]
}
```
Example,
```
{
  "token": "kyb_test",
  "business_token": "business_test",
  "status": "PENDING",
  "results": [
    {
      "component": "BUSINESS",
      "reference_id": "S-juhBJI29BoFVPE8IeJBE",
      "outcome": "PENDING",
      "outcome_reasons": [
        "AddressIssue",
        "TINIssue"
      ]
    },
    {
      "component": "PROPRIETOR",
      "reference_id": "S-iLfT69twgwpfIh5Ef6sS",
      "outcome": "SUCCESS",
      "outcome_reasons": []
    }
    {
      "component": "BENEFICIAL_OWNER1",
      "reference_id": "S-diiIOhOiHLYh5Gasy9dV",
      "outcome": "SUCCESS",
      "outcome_reasons": []
    },
    {
      "component": "BENEFICIAL_OWNER2",
      "reference_id": "S-rpZz2mj7QlbLucMo3kfg",
      "outcome": "SUCCESS",
      "outcome_reasons": []
    },
    {
      "component": "BENEFICIAL_OWNER3",
      "reference_id": "S-hgAjwqzrfr5FXxPh1arc",
      "outcome": "SUCCESS",
      "outcome_reasons": []
    },
    {
      "component": "BENEFICIAL_OWNER4",
      "reference_id": "S-9g8Hq9C91CrkGgvBrBnm",
      "outcome": "SUCCESS",
      "outcome_reasons": [],
    }
  ]
}
```
