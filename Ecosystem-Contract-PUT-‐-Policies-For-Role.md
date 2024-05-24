# PUT /contracts/policies/role/:id Endpoint

This endpoint is used to inject multiple policies into an ecosystem contract for a specific role based on a list of policy injections.

## Description

The `PUT /contracts/policies/role/:id` endpoint allows you to add multiple policies to an existing contract for a specific role. Each policy is generated from a rule from a policy catalog like the [PTX Reference Models](https://github.com/Prometheus-X-association/reference-models), then associated with the specified role in the contract. The endpoint takes the contract ID as a URL parameter and the role along with the list of policy injections in the request body.

## Request

### URL

`PUT /contracts/policies/role/:id`

- `:id` (string): The unique identifier of the contract to which the policies should be injected.

### Request Payload

The request payload should be an object with the following structure:

```typescript
{
  role: string; // The role to which the policies should be associated
  policies: PolicyInjection[]; // An array of PolicyInjection objects
}
```

Each `PolicyInjection` object has the following properties:

```typescript
{
  ruleId: string; // The ID of the rule from a policy catalog like the PTX Reference Models
  values: object; // An object containing value replacements for the rule
}
```

Example request payload:

```json
{
  "role": "employee",
  "policies": [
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
}
```

In this example, the payload specifies that the policies should be associated with the "employee" role. The first policy injection is generated from the rule with ID "rule-001", and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule. The second policy injection is generated from the rule with ID "rule-002", and the value `"read"` should replace the `@action` placeholder in that rule.

## Response

### Success Response

If the policies are successfully injected into the contract for the specified role, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "uid": "contract-ui",
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [...],
    "rolesAndObligations": [
      {
        "role": "employee",
        "policies": [
          {
            "description": "Policy description from rule-001",
            "permission": [...],
            "prohibition": [...]
          },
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
    "status": "signed"
    //...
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

- Role not defined (400 Bad Request):
  ```json
  {
    "error": "Role is not defined"
  }
  ```

- Internal server error (500 Internal Server Error):
  ```json
  {
    "error": "Internal server error"
  }
  ```

Additionally, other error scenarios like invalid request payload or policy catalog errors may occur, and appropriate error responses will be returned.