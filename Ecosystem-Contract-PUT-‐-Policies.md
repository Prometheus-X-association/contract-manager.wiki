# PUT /contracts/policies/:id Endpoint

This endpoint is used to inject multiple policies into an ecosystem contract based on a list of policy injections.

## Description

The `PUT /contracts/policies/:id` endpoint allows you to add multiple policies to an existing ecosystem contract. Each policy is generated from a rule from the [PTX Reference Models](https://github.com/Prometheus-X-association/reference-models) and associated with a specific role in the contract. The endpoint takes the contract ID as a URL parameter and the list of policy injections in the request body.

## Request

### URL

`PUT /contracts/policies/:id`

- `:id` (string): The unique identifier of the contract to which the policies should be injected.

### Request Payload

The request payload should be an array of `PolicyInjection` objects, where each object has the following properties:

```typescript
{
  role: string; // The role to which the policy should be associated
  ruleId: string; // The ID of the rule from a policy catalog / the [PTX Reference Models](https://github.com/Prometheus-X-association/reference-models)
  values: object; // An object containing value replacements for the rule
}
```

Example request payload:

```json
[
  {
    "role": "manager",
    "ruleId": "rule-001",
    "values": {
      "target": "http://example.com/data"
    }
  },
  {
    "role": "employee",
    "ruleId": "rule-002",
    "values": {
      "action": "read"
    }
  }
]
```

In this example, the payload contains two policy injections. The first one specifies that the policy should be associated with the "manager" role, generated from the rule with ID "rule-001", and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule. The second policy injection is for the "employee" role, generated from the rule with ID "rule-002", and the value `"read"` should replace the `@action` placeholder in that rule.

### Example Rule
```json
{
  // ...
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
  // ...
}
```

## Response

### Success Response

If the policies are successfully injected into the contract, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "uid": "contract-uid",
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [...],
    "rolesAndObligations": [
      {
        "role": "manager",
        "policies": [
          {
            "description": "Policy description from rule-001",
            "permission": [...],
            "prohibition": [...]
          }
        ]
      },
      {
        "role": "employee",
        "policies": [
          {
            "description": "Policy description from rule-002",
            "permission": [...],
            "prohibition": [...]
          }
        ]
      }
    ],
    "members": [...],
    "revokedMembers": [...],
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