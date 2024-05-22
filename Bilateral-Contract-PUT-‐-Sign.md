# PUT /bilaterals/sign/:id Endpoint

## Description

This endpoint is used to sign a bilateral contract by a specific party. It updates the contract with the provided signature and changes the contract status to "signed" if both parties have signed the contract.

## Request

### URL

`PUT /bilaterals/sign/:id`

Replace `:id` with the ID of the bilateral contract you want to sign.

### Request Payload

The request payload should include the signature details in the following format:

```json
{
  "party": "string",
  "value": "string"
}
```

- `party`: The party (organization or individual) signing the contract.
- `value`: The signature value (a digital signature, hash, or other verification data).

Example request payload:

```json
{
  "party": "corporation",
  "value": ""
}
```

## Response

### Success Response

If the contract is successfully signed, the response will contain the updated contract object.

Example success response:

```json
{
  "_id": "50726f6d6574686575732d58",
  "signatures": [
    {
      "party": "corporation A",
      "value": "0x000001"
    },
    {
      "party": "corporation B",
      "value": "0x000002"
    }
  ],
  "status": "signed",
  // ...
}
```

### Error Response

If an error occurs while signing the contract, the response will contain an error message and a status code (e.g., 500 for internal server errors).

Example error response:

```json
{
  "error": "An error occurred while signing the contract:",
  "message": "Cannot add a third participant."
}
```

This error response indicates that the contract already has two parties signed, and a third party cannot be added.