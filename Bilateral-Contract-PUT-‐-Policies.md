# PUT /bilaterals/policies/:id Endpoint

This endpoint is used to inject multiple policies into a bilateral contract.

## Description

The `PUT /bilaterals/policies/:id` endpoint allows you to add multiple policies to an existing bilateral contract. Each policy is generated from a rule available in your policy catalog (see PTX Reference Model) then associated with the contract. The endpoint takes the contract ID as a URL parameter and the list of policy injections in the request body.

## Request

### URL

`PUT /bilaterals/policies/:id`

- `:id` (string): The unique identifier of the bilateral contract to which the policies should be injected.

### Request Payload

The request payload should be an array of `PolicyInjection` objects, where each object has the following properties:

```typescript
{
  ruleId: string; // The ID of the rule from the policy catalog
  values: object; // An object containing value replacements for the rule
}
```

Example request payload:

```json
[
  {
    "ruleId": "rule-001",
    "values": {
      "target": "http://example.com/data"
    }
  },
  {
    "ruleId": "rule-002",
    "values": {
      "action": "read"
    }
  }
]
```

In this example, the payload contains two policy injections. The first one is generated from the rule with ID "rule-001", and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule. The second policy injection is generated from the rule with ID "rule-002", and the value `"read"` should replace the `@action` placeholder in that rule.

## Response

### Success Response

If the policies are successfully injected into the bilateral contract, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "uid": "contract-uid",
    "dataProvider": "provider",
    "dataConsumer": "consumer",
    "serviceOffering": "offering",
    "policy": [
      {
        "ruleId": "rule-001",
        "description": "Policy description from rule-001",
        "permission": [...],
        "prohibition": [...]
      },
      {
        "ruleId": "rule-002",
        "description": "Policy description from rule-002",
        "permission": [...],
        "prohibition": [...]
      }
    ],
    "purpose": [...],
    "signatures": [...],
    "revokedSignatures": [...],
    "negotiators": [...],
    "status": "signed",
    // ...
  }
}
```

### Error Response

If an error occurs during the policy injection process, the server will respond with an appropriate error status code and an error message.

Example error responses:

- Contract not found (404 Not Found):
  ```json
  {
    "error": "Contract not found"
  }
  ```

- Internal server error (500 Internal Server Error):
  ```json
  {
    "error": "Internal server error"
  }
  ```

Additionally, other error scenarios like invalid request payload or policy catalog errors may occur, and appropriate error responses will be returned.