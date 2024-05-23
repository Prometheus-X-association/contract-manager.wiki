# DELETE /bilaterals/sign/revoke/:id/:identifier Endpoint  

## Description

This endpoint is used to revoke a signature from a bilateral contract, allowing a signatory party or an administrator to withdraw the agreement to the contract terms. It takes the contract ID and the signatory party's identifier as route parameters. The identifier is currently a centralized string ID, with the objective of transitioning to a decentralized identifier (DID).

## Request

### URL

`DELETE /bilaterals/sign/revoke/:id/:identifier`

### URL Parameters

- `id`: The unique identifier of the bilateral contract.
- `identifier`: The identifier of the signatory party revoking their signature.

## Response

### Success Response

**Status Code:** 200 OK

**Response Body Example:**

```json
{
  "_id": "50726f6d6574686575732d58",
  "contractName": "Sample Contract",
  "partyA": {
    "identifier": "did:example:123",
    "name": "Party A"
  },
  "partyB": {
    "identifier": "did:example:456",
    "name": "Party B"
  },
  "signatures": [
    {
      "identifier": "did:example:123",
      "signature": "0x1234..."
    }
  ],
  "revokedSignatures": [
    {
      "identifier": "did:example:456",
      "signature": "0x5678..."
    }
  ],
  "status": "revoked"
}
```

### Error Response

**Status Code:** 500 Internal Server Error

**Response Body:**

```json
{
  "message": "Internal server error"
}
```

The error response is sent when an unexpected error occurs during the process of revoking the signature.