# PUT /contracts/policy/:id Endpoint

This endpoint is used to inject a policy into a contract based on a specified role and a rule from the [Reference Models Repository](https://github.com/Prometheus-X-association/reference-models).

## Description

The `PUT /contracts/policy/:id` endpoint allows you to add a new policy to an existing ecosystem contract. The policy is generated from a rule available in the [Reference Models Repository](https://github.com/Prometheus-X-association/reference-models). This policy is associated with a specific role in the contract. The endpoint takes the contract ID as a URL parameter and the policy injection details in the request body.

## Request

### URL

`PUT /contracts/policy/:id`

- `:id` (string): The unique identifier of the contract to which the policy should be injected.

### Request Payload

The request payload should contain a `PolicyInjection` object with the following properties:

```typescript
{
  role: string; // The role to which the policy should be associated
  ruleId: string; // The ID of the rule from a policy catalog or [PTX Reference Models](https://github.com/Prometheus-X-association/reference-models)
  values: object; // An object containing value replacements for the rule
}
```

### Rule example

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
Example request payload:

```json
{
  "role": "manager",
  "ruleId": "rule-001",
  "values": {
    "target": "http://example.com/data"
  }
}
```

In this example, the payload specifies that the policy should be associated with the fictive "manager" role, generated from a rule with ID "rule-001", and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule.

## Response

### Success Response

If the policy is successfully injected into the contract, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "uid": "contract-uid",
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [],
    "rolesAndObligations": [
      {
        "role": "manager",
        "policies": [
          {
            "description": "Policy description from the rule",
            "permission": [],
            "prohibition": []
          }
        ]
      }
    ],
    "members": [],
    "revokedMembers": [],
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

- Role not defined (500 Internal Server Error):
  ```json
  {
    "error": "[Contract/Controller: injectRolePolicy] Role is not defined."
  }
  ```

Additionally, other error scenarios like invalid request payload or policy catalog errors may occur, and appropriate error responses will be returned.