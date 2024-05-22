# PUT /bilaterals/negociator/:id Endpoint

This endpoint allows you to add a negotiator or participant to an existing bilateral contract.

## Description

The `PUT /bilaterals/negociator/:id` endpoint takes the contract ID as a parameter in the URL and the negotiator's identifier in the request body (to be replaced by a decentralized DID in the futur). It updates the `negotiators` array in the corresponding contract document by adding the provided identifier.

## Request

### URL

`PUT /bilaterals/negociator/:id`

Replace `:id` with the actual ID of the contract you want to update.

### Request Payload

The request payload should be a JSON object containing the `did` property, which currently represents a centralized string identifier for the negotiator.

Example request payload:

```json
{
  "did": "negotiator123"
}
```

## Response

### Success Response

If the operation is successful, the endpoint returns a JSON object representing the updated contract document with the new negotiator added to the `negotiators` array.

Example success response:

```json
{
  "_id": "50726f6d6574686575732d58",
  "uid": "contract123",
  "dataProvider": "provider",
  "dataConsumer": "consumer",
  "serviceOffering": "offering",
  "policy": [...],
  "signatures": [...],
  "negotiators": [
    { "did": "negotiator123" }
  ],
  "status": "under_negotiation",
  ...
}
```

### Error Response

If there are any errors during the operation, the endpoint will return an error response with an appropriate HTTP status code and an error message.

Example error response:

```json
{
  "error": "An error occurred while adding the contract negotiator: ...",
  "message": "The contract does not exist."
}
```

This error response indicates that the contract with the provided ID was not found in the database.