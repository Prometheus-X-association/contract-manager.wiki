# Endpoint: GET /bilaterals/all/

This endpoint retrieves all bilateral contracts stored in the database. Contracts can have different statuses.

## Description

The `GET /bilaterals/all/` endpoint is used to retrieve the list of all available bilateral contracts. It accepts an optional `status` query parameter to filter contracts by their status.

## Query Parameters

- `status` (optional): A string representing the status of the contracts to retrieve. If the value starts with `not`, contracts with a status different from the excluded value (using `not`) will be returned.

Possible statuses are:

- `signed`: The contract has been signed and is in effect. (not-signed to exclude)
- `revoked`: The contract has been revoked. (not-revoked to exclude)
- `under_negotiation`: The contract is under negotiation. (not-under_negotiation to exclude)
- `pending`: The contract is pending approval or other actions. (not-pending to exclude)

## Response

On success, the endpoint returns a JSON object containing a list of bilateral contracts under the `contracts` key.

## Response Examples

```json
{
  "contracts": [
    {
      "_id": "60b9c9e9e5c3b31d4cc4d8f6",
      "status": "signed",
      "... other properties ..."
    },
    {
      "_id": "60b9c9e9e5c3b31d4cc4d8f7",
      "status": "revoked",
      "... other properties ..."
    },
    {
      "_id": "60b9c9e9e5c3b31d4cc4d8f8",
      "status": "under_negotiation",
      "... other properties ..."
    },
    {
      "_id": "60b9c9e9e5c3b31d4cc4d8f9",
      "status": "pending",
      "... other properties ..."
    }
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
