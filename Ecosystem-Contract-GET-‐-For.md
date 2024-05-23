# Endpoint: GET /contracts/for/:did

This endpoint retrieves ecosystem contracts for a specific participant ID registered in a centralized catalog, with optional filters.
Note: The ID is represented by `did` in anticipation of a future update to use decentralized identifiers or DIDs.

## Description

The `GET /contracts/for/:did` endpoint retrieves ecosystem contracts associated with a given participant ID. It provides the ability to filter the results based on whether the participant has signed the contract or not.

## URL

```
GET /contracts/for/:did?hasSigned=<boolean>
```

## Parameters

- **did** (required): The participant ID for which to retrieve contracts. It is passed as a path parameter in the URL.
- **hasSigned** (optional): A boolean indicating whether to filter the contracts based on the participant's signature. If set to `true`, only contracts signed by the participant will be returned. If set to `false`, only contracts not signed by the participant will be returned. If not specified, no filter is applied.

## Responses

### Success

If the request is successful, the endpoint returns a JSON object containing the ecosystem contracts matching the specified filters.

```json
{
  "contracts": [
    {
      // Ecosystem contract properties
    },
    // ...
  ]
}
```

### Error Response

On error, the endpoint returns an HTTP `500 Internal Server Error` status code with a JSON object containing `error` property.

Example error response:

```json
{
  "error": "Error while retrieving ecosystem contracts: The error message"
}
```

## Usage Examples

Retrieve all ecosystem contracts for the participant ID `50726f6d6574686575732d58` regardless of signature:

```
GET /contracts/for/50726f6d6574686575732d58
```

Retrieve all signed ecosystem contracts for the participant ID `50726f6d6574686575732d59`:

```
GET /contracts/for/50726f6d6574686575732d59?hasSigned=true
```

Retrieve all ecosystem contracts not signed by the participant ID `50726f6d6574686575732d5a`:

```
GET /contracts/for/50726f6d6574686575732d5a?hasSigned=false
```

## Notes

- The participant ID passed as a path parameter is base64-encoded and decoded in the service before being used for the query.
- In the future, this endpoint will be updated to use decentralized DIDs instead of centralized participant IDs.
