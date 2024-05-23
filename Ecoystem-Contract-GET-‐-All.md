# GET /contracts/all/ Endpoint

## Description

The GET /contracts/all/ endpoint is used to retrieve the list of all available ecosystem contracts. It accepts an optional status query parameter to filter contracts by their status.

## Request

### URL

`GET /contracts/all/`

### Query Parameters

- `status` (optional): A string representing the status of the contracts to retrieve. If the value starts with not, contracts with a status different from the excluded value (using not) will be returned.

## Response

### Success Response

If the request is successful, the server will respond with a `200 OK` status code and a JSON object containing an array of contract documents.

Example success response:

```json
{
  "contracts": [
    {
      "uid": "unique-contract-id",
      "profile": "contract-profile",
      "ecosystem": "contract-ecosystem",
      "orchestrator": "contract-orchestrator",
      "serviceOfferings": [
        {
          "participant": "participant-id",
          "serviceOffering": "service-offering-id",
          "policies": [
            // policies for this service offering
          ]
        }
      ],
      "rolesAndObligations": [
        {
          "role": "participant-role",
          "policies": [
            // policies for this role
          ]
        }
      ],
      "members": [
        {
          "participant": "participant-id",
          "role": "participant-role",
          "signature": "participant-signature",
          "date": "2024-05-23T10:33:45.000Z"
        }
      ],
      "revokedMembers": [],
      "status": "pending",
      "createdAt": "2024-05-23T10:33:45.000Z",
      "updatedAt": "2024-05-23T10:33:45.000Z",
      "_id": "50726f6d6574686575732d58"
    }
  ]
}
```

### Error Response

If there is an error while retrieving the contracts, the server will respond with an appropriate error status code and an error message in the response body.

Example error response:

```json
{
  "error": "Error while retrieving contracts: An error occurred"
}
```