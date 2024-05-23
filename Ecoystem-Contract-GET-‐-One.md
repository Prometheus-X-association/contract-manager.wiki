# Endpoint: GET /contracts/:id

This endpoint retrieves the details of a specific ecosystem contract by its unique identifier (`id`).

## Description

The `GET /contracts/:id` endpoint allows you to retrieve the details of an ecosystem contract based on its unique identifier.

## URL

```
GET /contracts/:id
```

## Parameters

- `id` (required): The unique identifier of the ecosystem contract you want to retrieve. It is passed as a path parameter in the URL.

## Responses

### Success Response

If the ecosystem contract is found, the endpoint returns an HTTP `200 OK` status code with the contract details in the response body.

```json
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
  "purpose": [
    {
      "uid": "purpose-id",
      "purpose": "purpose-description",
      "action": "action-description",
      "assigner": "assigner-id",
      "assignee": "assignee-id",
      "purposeCategory": "purpose-category",
      "consentType": "consent-type",
      "piiCategory": "pii-category",
      "primaryPurpose": "primary-purpose",
      "termination": "termination-conditions",
      "thirdPartyDisclosure": "third-party-disclosure",
      "thirdPartyName": "third-party-name"
    }
  ],
  "members": [
    {
      "participant": "participant-id",
      "role": "participant-role",
      "signature": "participant-signature",
      "date": "2024-05-23T12:11:21.000Z"
    }
  ],
  "revokedMembers": [],
  "status": "pending",
  "createdAt": "2024-05-23T12:11:21.000Z",
  "updatedAt": "2024-05-23T12:11:21.000Z",
  "_id": "50726f6d6574686575732d58"
}
```

### Contract Not Found

If no ecosystem contract is found with the provided identifier, the endpoint returns an HTTP `404 Not Found` status code with an error message in the response body.

```json
{
  "error": "Contract not found."
}
```

### Server Error

In case of an unexpected error on the server, the endpoint returns an HTTP `500 Internal Server Error` status code with an error message in the response body.

```json
{
  "error": "An error occurred while retrieving the contract."
}
```

## Usage Examples

To retrieve the details of an ecosystem contract with the identifier `50726f6d6574686575732d58`, you can send a GET request to the following URL:

```
GET /contracts/50726f6d6574686575732d58
```

This request should return the details of the ecosystem contract as a JSON object.