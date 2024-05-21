# Endpoint: getContractsFor

This endpoint retrieves bilateral contracts for a specific participant ID registered in a centralized catalog, with optional filters. The variable is named `did` in anticipation of a future update where it will represent a decentralized identifier (DID).

## Description

The `getContractsFor` endpoint retrieves bilateral contracts associated with a given participant ID. It provides the ability to filter the results based on two optional parameters:

1. **isParticipant**: Indicates whether the ID is a participant in the contract.
2. **hasSigned**: Indicates whether the contract is signed by the ID.

## URL

```
/api/bilaterals/for/:did?isParticipant=<boolean>&hasSigned=<boolean>
```

## Parameters

- **did** (required): The participant ID for which to retrieve contracts. It is passed as parameter in the URL.
- **isParticipant** (optional): A boolean indicating whether the ID is a participant in the contract. If not specified, no filter is applied.
- **hasSigned** (optional): A boolean indicating whether the ID has signed the contract. If not specified, no filter is applied.

## Responses

### Success

If the request is successful, the endpoint returns a JSON object containing the bilateral contracts matching the specified filters.

```json
{
  "contracts": [
    {
      // Bilateral contract properties
    },
    // ...
  ]
}
```

### Error Response

On error, the endpoint returns an HTTP `500 Internal Server Error` status code with a JSON object containing `message` and `error` properties.

Example error response:

```json
{
  message: 'Error while fetching contracts.',
  error: 'The error message',
}
```


## Usage Examples

Retrieve all bilateral contracts for the participant ID `participant123` where the ID is a participant:

```
GET /api/bilaterals/for/participant123?isParticipant=true
```

Retrieve all signed bilateral contracts for the participant ID `participant456`:

```
GET /api/bilaterals/for/participant456?hasSigned=true
```

## Notes

- The participant ID passed as a parameter is base64-encoded and decoded in the service before being used for the query.
- In the future, this endpoint will be updated to use decentralized DIDs instead of centralized participant IDs.
- The `negotiator` and `signed` filters are constructed based on the `isParticipant` and `hasSigned` parameters.
