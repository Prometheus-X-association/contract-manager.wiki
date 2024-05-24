# PUT /contracts/:id Endpoint

This endpoint is used to update an existing contract.

## Description

The `PUT /contracts/:id` endpoint allows you to update an ecosystem contract. It accepts the contract ID as a URL parameter and the updated contract data in the request body.

## Request

### URL

`PUT /contracts/:id`

- `:id` (string): The unique identifier of the contract to be updated.

### Request Payload

The request payload should contain the fields to be updated in the ecosystem contract.

Example request payload:

```json
{
  "serviceOfferings": [
    {
      "participant": "participantId1",
      "serviceOffering": "Updated Service Offering",
      "policies": [
        {
          "description": "Updated policy description",
          "permission": [
            {
              "action": "read",
              "target": "http://target",
              "constraint": [
                {
                  "leftOperand": "role",
                  "operator": "in",
                  "rightOperand": ["admin", "manager"]
                }
              ]
            }
          ],
          "prohibition": []
        }
      ]
    }
  ],
}
```

Only the fields provided in the request payload will be updated. Fields not present in the payload will remain unchanged.

## Response

### Success Response

If the contract is successfully updated, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "ecosystem": "ecosystem-id",
  "orchestrator": "orchestrator-id",
  members: [
    // ...
  ]
  "serviceOfferings": [
    {
      "participant": "participantId1",
      "serviceOffering": "Updated Service Offering",
      "policies": [
        {
          "description": "Updated policy description",
          "permission": [
            {
              "action": "read",
              "target": "http://target",
              "constraint": [
                {
                  "leftOperand": "role",
                  "operator": "in",
                  "rightOperand": [
                    "admin",
                    "manager"
                  ]
                }
              ]
            }
          ],
          "prohibition": []
        }
      ]
    }
  ],
  "rolesAndObligations": [],
  "members": [],
  "revokedMembers": [],
  "status": "signed",
  // ...
}
```

### Error Response

If an error occurs during the contract update process, the server will respond with an appropriate error status code and an error message.

Example error response:

```json
{
  "error": "An error occurred while updating the contract."
}
```

Possible error scenarios include:

- Contract not found (404 Not Found)
- Error updating the contract document (500 Internal Server Error)