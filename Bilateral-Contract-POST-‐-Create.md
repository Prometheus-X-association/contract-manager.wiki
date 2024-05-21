# POST /bilaterals/ Endpoint

This endpoint allows the creation a new bilateral contract.

## Description

The `/bilaterals/` endpoint is used to create a new bilateral contract between a data provider and a data consumer. It accepts the contract data in the request payload and returns the newly created contract.

## Request

### URL

`POST /bilaterals/`

### Request Payload

The request payload must contain a JSON object with the following properties:

- `contract` (required): Object containing the bilateral contract data.

Example request payload:

```json
{
  "contract": {
    "dataProvider": "did:example:provider",
    "dataConsumer": "did:example:consumer",
    "serviceOffering": "https://example.com/service-offering"
  }
}
```

## Response

### Success Response

On success, the endpoint returns an HTTP status code `201 Created` with the newly created bilateral contract in the response body.

Example success response:

```json
{
  "dataProvider": "did:example:provider",
  "dataConsumer": "did:example:consumer",
  "serviceOffering": "https://example.com/service-offering",
  "negotiators": [
    {
      "did": "did:example:provider"
    },
    {
      "did": "did:example:consumer"
    }
  ],
  "_id": "60b9c9f9e9f8f0b8d8c9d9e9",
  "createdAt": "2021-06-03T12:34:56.789Z",
  "updatedAt": "2021-06-03T12:34:56.789Z"
}
```

### Error Response

On error, the endpoint returns an HTTP status code `500 Internal Server Error` with a JSON object containing `message` and `error` properties.

Example error response:

```json
{
  "message": "An error occurred while creating the contract.",
  "error": "Missing required fields: dataProvider dataConsumer serviceOffering"
}
```