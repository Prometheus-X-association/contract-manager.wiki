# DELETE /contracts/sign/revoke/:id/:did Endpoint

This endpoint is used to revoke a member's signature from an ecosystem contract identified by the contract ID and the member's/participant's decentralized identifier (DID).

## Description

The `DELETE /contracts/sign/revoke/:id/:did` endpoint allows a participant to revoke a signature from an ecosystem contract. It takes the contract ID and the member's DID as URL parameters. The endpoint removes the member's signature from the `members` array and adds it to the `revokedMembers` array of the contract. Additionally, it updates the contract status to "revoked".

## Request

### URL

`DELETE /contracts/sign/revoke/:id/:did`

- `:id` (string): The unique identifier of the contract.
- `:did` (string): The decentralized identifier (DID) of the member revoking their signature.

## Response

### Success Response

If the signature is successfully revoked, the server will respond with a `200 OK` status code and the updated contract object.

Example success response:

```json
{
  "_id": "50726f6d6574686575732d58",
  "uid": "contract-uid",
  "profile": "contract-profile",
  "ecosystem": "contract-ecosystem",
  "orchestrator": "orchestrator-id",
  "serviceOfferings": [...],
  "rolesAndObligations": [...],
  "members": [...],
  "revokedMembers": [
    {
      "participant": "participant ID/DID",
      "signature": "revokedSignature"
    }
  ],
  "status": "revoked",
  // ...
}
```

### Error Response

If an error occurs during the signature revocation process, the server will respond with an appropriate error status code and an error message.

Example error response:

```json
{
  "message": "Internal server error"
}
```

Possible error scenarios include:

- Contract not found (404 Not Found)
- Member signature not found for the specified DID (404 Not Found)
- Error updating the contract document (500 Internal Server Error)

### Note
Currently, a centralized ID is being used, but the term "DID" (Decentralized Identifier) is used with the intention of evolving towards the use of decentralized identifiers in the future, aligning with the principles of decentralized identity management, enhancing security, privacy, and interoperability.
