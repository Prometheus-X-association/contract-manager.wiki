### Endpoint GET /bilaterals/:id

This endpoint allows you to retrieve the details of a specific bilateral contract using its identifier (`id`).

#### URL

`GET /bilaterals/:id`

#### URL Parameters

- `id` (required): The unique identifier of the bilateral contract you want to retrieve.

#### Responses

##### Successful Response

If the bilateral contract is found, the endpoint returns a `200 OK` status code with the contract details in the response body.

```json
{
  "dataProvider": "provider",
  "dataConsumer": "consumer",
  ...
}
```

##### Contract Not Found

If no bilateral contract is found with the provided identifier, the endpoint returns a `404 Not Found` status code with an error message in the response body.

```json
{
  "error": "Contract not found."
}
```

##### Server Error

In case of an unexpected error on the server, the endpoint returns a `500 Internal Server Error` status code with an error message in the response body.

```json
{
  "error": "An error occurred while retrieving the contract."
}
```

#### Usage Example

To retrieve the details of a bilateral contract with the identifier `50726f6d6574686575732d58`, you can send a GET request to the following URL:

```
GET /bilaterals/50726f6d6574686575732d58
```

This request should return the details of the bilateral contract as a JSON object.
