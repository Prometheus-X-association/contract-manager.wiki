# PUT /bilaterals/:id Endpoint

This endpoint allows updating an existing bilateral contract.

## Description

The `/bilaterals/:id` endpoint is used to update an existing bilateral contract. It accepts the contract ID in the URL path and the updated contract data in the request payload. It returns the updated bilateral contract.

## Request

### URL

`PUT /bilaterals/:id`

### URL Parameters

- `id` (required): The unique identifier of the bilateral contract to update.

### Request Payload

The request payload must contain a JSON object with the properties to be updated for the bilateral contract. The following properties can be updated:

- `dataProvider`: The data provider's identifier.
- `dataConsumer`: The data consumer's identifier.
- `serviceOffering`: The URL of the service offering.
- `profile`: The profile associated with the contract.
- `policy`: An array of policy objects defining permissions and prohibitions.
- `purpose`: An array of purpose objects describing the purposes for data processing.
- `signatures`: An array of signature objects representing the parties' signatures.
- `revokedSignatures`: An array of revoked signature objects.
- `negotiators`: An array of negotiator identifiers.
- `status`: The current status of the contract (e.g., 'signed', 'revoked', 'under_negotiation', 'pending').
- `terminationAndValidity`: An object containing the effective date and termination period.
- `limitationOfLiability`: The limitation of liability date.
- `termsAndConditions`: The terms and conditions of the contract.

Example request payload:

```json
{
  "dataProvider": "did:example:provider",
  "dataConsumer": "did:example:consumer",
  "serviceOffering": "https://updated.example.com/service-offering",
}
```

## Response

### Success Response

On success, the endpoint returns an HTTP status code `200 OK` with the updated bilateral contract in the response body.

Example success response:

```json
{
  "_id": "612345678901234567890123",
  "uid": "contract-123",
  "dataProvider": "did:example:provider",
  "dataConsumer": "did:example:consumer",
  "serviceOffering": "https://updated.example.com/service-offering",
  "profile": "https://example.com/profile",
  "policy": [...],
  "signatures": [...],
  "revokedSignatures": [],
  "negotiators": [
    { "did": "did:example:provider" },
    { "did": "did:example:consumer" }
  ],
  "status": "under_negotiation",
  "limitationOfLiability": "2025-05-01T00:00:00.000Z",
  "termsAndConditions": "These are the updated terms and conditions...",
  ...
}
```

### Error Responses

On error, the endpoint returns an appropriate HTTP status code and a JSON object containing `message` and `error` properties.

#### Not Found Error

If the provided contract ID does not match any existing contract, the endpoint returns an HTTP status code `404 Not Found`.

Example not found error response:

```json
{
  "error": "Contract not found."
}
```

#### Internal Server Error

If an internal server error occurs during the update process, the endpoint returns an HTTP status code `500 Internal Server Error`.

Example internal server error response:

```json
{
  "message": "An error occurred while updating the contract.",
  "error": "Internal server error details"
}
```