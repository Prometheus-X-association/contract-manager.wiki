# PUT /contracts/policies/offering/:id Endpoint

This endpoint is used to inject multiple policies into an ecosystem contract for a specific given service offering and participant.

## Description

The `PUT /contracts/policies/offering/:id` endpoint allows you to add multiple policies to an existing ecosystem contract for a specific given service offering associated with a particular participant. Each policy is generated from a rule in a policy catalog ([see PTX Resource Models](https://github.com/Prometheus-X-association/reference-models/tree/main/src/references/rules)) and associated with the specified service offering and participant in the contract. The endpoint takes the contract ID as a URL parameter and the service offering, participant, and policy injections in the request body.

## Request

### URL

`PUT /contracts/policies/offering/:id`

- `:id` (string): The unique identifier of the contract to which the policies should be injected.

### Request Payload

The request payload should be an object with the following structure:

```typescript
{
  serviceOffering: string; // The service offering to which the policies should be associated
  participant: string; // The participant associated with the service offering
  policies: PolicyInjection[]; // An array of PolicyInjection objects
}
```

Each `PolicyInjection` object has the following properties:

```typescript
{
  ruleId: string; // The ID of the rule from the policy catalog
  values: object; // An object containing value replacements for the rule
}
```

Example request payload:

```json
{
  "serviceOffering": "service-offering-a",
  "participant": "corp-a",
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

In this example, the payload specifies that the policies should be associated with the "service-offering-a" service offering and the participant "corp-a". The first policy injection is generated from the rule with ID "rule-001", and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule. The second policy injection is generated from the rule with ID "rule-002", and the value `"read"` should replace the `@action` placeholder in that rule.

## Response

### Success Response

If the policies are successfully injected into the contract for the specified service offering and participant, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [
      {
        "participant": "corp-a",
        "serviceOffering": "service-offering-a",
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
    "rolesAndObligations": [...],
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

- Invalid payload (400 Bad Request):
  ```json
  {
    "error": "Invalid payload"
  }
  ```

- Internal server error (500 Internal Server Error):
  ```json
  {
    "error": "Internal server error"
  }
  ```

Additionally, other error scenarios like invalid request payload or policy catalog errors may occur, and appropriate error responses will be returned.