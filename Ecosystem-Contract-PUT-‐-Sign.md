# PUT /contracts/sign/:id Endpoint

This endpoint is used to sign an ecosystem contract by adding a member's signature to the contract. It allows members / participants to sign a contract and updates the contract status.

## Description

The `PUT /contracts/sign/:id` endpoint is responsible for updating an existing contract with a new member signature. It takes the contract ID as a URL parameter and the member signature data in the request body. If the member already exists, their signature is updated; otherwise, a new member is added to the contract. After adding the signature, the endpoint checks if all required signatures (including the orchestrator's signature) are present. If so, the contract status is updated to "signed".

## Request

### URL

`PUT /contracts/sign/:id`

### Request Payload

The request payload should contain the member's signature information in the following format:

```json
{
  "participant": "participantId",
  "signature": "memberSignature"
}
```

- `participant` (string): The identifier of the participant signing the contract.
- `signature` (string): The digital signature of the participant.

## Response

### Success Response

If the contract is successfully updated with the new signature, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "uid": "contractUid",
  "profile": "contractProfile",
  "ecosystem": "contractEcosystem",
  "orchestrator": "orchestratorId",
  "serviceOfferings": [],
  "rolesAndObligations": [],
  "members": [
    {
      "participant": "participantId",
      "signature": "memberSignature"
    },
    // ...
  ],
  "revokedMembers": [...],
  "status": "signed",
  // ...
}
```

### Error Response

If an error occurs during the signing process, the server will respond with an appropriate error status code and an error message.

Example error response:

```json
{
  "error": "An error occurred while signing the contract."
}
```

Possible error scenarios include:

- Contract not found (404 Not Found)
- Error updating the contract document (500 Internal Server Error)

### Note
The contract status is updated to 'signed' only if the orchestrator has signed along with at least one other party.