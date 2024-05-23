# POST /contracts/ Endpoint

## Description

This endpoint allows participants to generate an ecosystem contract. An ecosystem contract represents an agreement between multiple parties, defining their roles, obligations, and permissions.

## Request

### URL

`POST /contracts/`

### Request Payload

The request payload should be a JSON object containing the contract data.

Example request payload:

```json
{
  "uid": "unique-contract-id",
  "ecosystem": "contract-ecosystem",
  "orchestrator": "contract-orchestrator",
  "serviceOfferings": [
    {
      "participant": "participant-id",
      "serviceOffering": "service-offering-id",
      "policies": []
    }
  ],
  "members": [
    {
      "participant": "participant-id",
      "role": "participant-role",
      "signature": "participant-signature"
    }
  ],
  // ...
}
```

## Response

### Success Response

If the contract creation is successful, the server will respond with a `201 Created` status code and the generated contract document in the response body.

Example success response:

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
      "date": "2024-05-23T09:01:25.000Z"
    }
  ],
  "revokedMembers": [],
  "status": "pending",
  "jsonLD": "contract-json-ld",
  "createdAt": "2024-05-23T09:01:25.000Z",
  "updatedAt": "2024-05-23T09:01:25.000Z",
  "_id": "50726f6d6574686575732d58"
}
```

### Error Response

If there is an error during the contract creation process, the server will respond with an appropriate error status code and an error message in the response body.

Example error response:

```json
{
  "message": "An error occurred while creating the contract.",
  "error": "Input contract undefined"
}
```