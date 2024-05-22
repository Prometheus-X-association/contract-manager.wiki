# PUT /bilaterals/policy/:id Endpoint
The `PUT /bilaterals/policy/:id` endpoint is used to inject or update a policy into an existing bilateral contract. This operation allows you to dynamically modify the ODRL permissions and prohibitions associated with a contract by incorporating predefined policy rules.

## Description
This endpoint takes a contract ID and a policy ID as input, along with optional replacement values. It retrieves the corresponding policy rule from a centralized rules catalog, applies the replacement values if provided, and injects or updates the policy within the specified contract.

## Request
### URL
`PUT /bilaterals/policy/:id`

### Request Payload
The request payload should be in JSON format and should include the following properties:

- `policyId` (string, required): The unique identifier of the policy rule to be injected or updated.
- `values` (object, optional): An object containing key-value pairs to replace placeholders in the policy rule.

The `values` object can be used to replace placeholders in the policy rule with specific values. For example, the `target` property in the policy rule's `permission` or `prohibition` objects can be a placeholder that starts with `@{` and ends with `}`.

Example request payload:
```json
{
  "policyId": "rule-access-1",
  "values": {
    "target": "personal_data"
  }
}
```

Rule rule-access-1:
```json
{
  "@context": {
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "description": {
      "@id": "https://schema.org/description",
      "@container": "@language"
    }
  },
  "@id": "https://raw.githubusercontent.com/Prometheus-X-association/reference-models/main/src/references/rules/rule-access-1.json",
  "title": {
    "@type": "xsd/string",
    "@value": "No Restriction"
  },
  "uid": "rule-access-1",
  "name": "No Restriction",
  "description": [
    {
      "@value": "CAN use data without any restrictions",
      "@language": "en"
    }
  ],
  // ============ POLICY ============
  "policy": {
    "permission": [
      {
        "action": "use",
        "target": "@{target}",
        "constraint": []
      }
    ]
  },
  // =================================
  "requestedFields": [
    "target"
  ]
}
```

In the above example, the placeholder `@{target}` in the policy rule will be replaced with the value `"personal_data"`.


## Response
### Success Response
If the policy injection or update is successful, the endpoint will return an HTTP status code of `200 OK` and a JSON response containing the updated contract object.

Example success response:
```json
{
  "contract": {
    "_id": "50726f6d6574686575732d58",
    "uid": "contract-001",
    "dataProvider": "provider",
    "dataConsumer": "consumer",
    "serviceOffering": "offering",
    "policy": [
      {
        "uid": "rule-access-1",
        "description": "CAN use data without any restrictions",
        "permission": [
          {
            "action": "use",
            "target": "personal_data",
            "constraint": []
          }
        ],
        "prohibition": []
      }
    ],
    // ...
  }
}
```

### Error Response
If an error occurs during the policy injection or update process, the endpoint will return an appropriate HTTP status code and a JSON response containing an error message.

Example error response:
```json
{
  "error": "Contract not found"
}
```

Possible error scenarios include:
- Contract not found (404 Not Found)
- Invalid policy ID (400 Bad Request)
- Error retrieving policy rule from the catalog (500 Internal Server Error)
- Error injecting or updating the policy in the contract (500 Internal Server Error)