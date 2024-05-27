# PUT /contracts/policies/roles/:id Endpoint

This endpoint is used to inject multiple policies into an ecosystem contract for specified roles based on a list of policy injections.

## Description

The `PUT /contracts/policies/roles/:id` endpoint allows you to add multiple policies to an existing ecosytem contract for one or more roles. Each policy is generated from a rule from a policy catalog and associated with the specified roles in the contract. The endpoint takes the contract ID as a URL parameter and an array of objects containing roles and policy injection objects in the request body.

## Request

### URL

`PUT /contracts/policies/roles/:id`

- `:id` (string): The unique identifier of the contract to which the policies should be injected.

### Request Payload

The request payload should be an array of objects with the following structure:

```typescript
{
  roles: string[]; // An array of roles to which the policies should be associated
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
[
  {
    "roles": ["role-a", "role-b"],
    "policies": [
      {
        "ruleId": "rule-001",
        "values": {
          "target": "http://example.com/data"
        }
      }
    ]
  },
  {
    "roles": ["role-c"],
    "policies": [
      {
        "ruleId": "rule-002",
        "values": {
          "action": "read"
        }
      },
      {
        "ruleId": "rule-003",
        "values": {
          "target": "http://example.com/logs"
        }
      }
    ]
  }
]
```

In this example, the payload contains two entries. The first entry specifies that the policy generated from the rule with ID "rule-001" should be associated with the "role-a" & "role-b" roles, and the value `"http://example.com/data"` should replace the `@target` placeholder in the rule. The second entry specifies that two policies, generated from the rules with IDs "rule-002" and "rule-003", should be associated with the "role-c" role, and the values `"read"` & `"http://example.com/logs"` should replace the respective placeholders in those rules.

## Response

### Success Response

If the policies are successfully injected into the contract for the specified roles, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "contract": {
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [...],
    "rolesAndObligations": [
      {
        "role": "role-a",
        "policies": [
          {
            "description": "Policy description from rule-001",
            "permission": [...],
            "prohibition": [...]
          }
        ]
      },
      {
        "role": "role-b",
        "policies": [
          {
            "description": "Policy description from rule-001",
            "permission": [...],
            "prohibition": [...]
          }
        ]
      },
      {
        "role": "role-c",
        "policies": [
          {
            "description": "Policy description from rule-002",
            "permission": [...],
            "prohibition": [...]
          },
          {
            "description": "Policy description from rule-003",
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

- Invalid roles (400 Bad Request):
  ```json
  {
    "error": "Invalid roles"
  }
  ```

- Internal server error (500 Internal Server Error):
  ```json
  {
    "error": "Internal server error"
  }
  ```

Additionally, other error scenarios like invalid request payload or policy catalog errors may occur, and appropriate error responses will be returned.