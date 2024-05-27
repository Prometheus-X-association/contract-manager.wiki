# DELETE /contracts/policies/offering/:contractId/:offeringId/:participantId Endpoint

This endpoint is used to remove all policies associated with a specific service offering and participant from an ecosystem contract.

## Description

The `DELETE /contracts/policies/offering/:contractId/:offeringId/:participantId` endpoint allows you to remove all policies related to a specific service offering and participant from an existing contract. The endpoint takes the contract ID, service offering ID, and participant ID as URL parameters.

## Request

### URL

`DELETE /contracts/policies/offering/:contractId/:offeringId/:participantId`

- `:contractId` (string): The unique identifier of the contract from which the policies should be removed.
- `:offeringId` (string): The identifier of the service offering associated with the policies to be removed.
- `:participantId` (string): The identifier of the participant associated with the policies to be removed.

## Response

### Success Response

If the policies are successfully removed from the contract for the specified service offering and participant, the server will respond with a `200 OK` status code and the updated contract object.


### Example
`DELETE /contracts/policies/offering/contract-id-a/service-a/corp-a`


Example success response:

```json
{
  "contract": {
    "ecosystem": "contract-ecosystem",
    "orchestrator": "orchestrator-id",
    "serviceOfferings": [
      {
        "participant": "corp-a",
        "serviceOffering": "service-a",
        "policies": []
      }
    ],
    "rolesAndObligations": [...],
    "purpose": [...],
    "members": [...],
    "revokedMembers": [...],
    "status": "signed",
  }
}
```

In the example response, the `policies` array for the service offering and participant specified in the request is now empty.

### Error Response

If an error occurs during the policy removal process, the server will respond with an appropriate error status code and an error message.

Example error responses:

- Contract not found (404 Not Found):
  ```json
  {
    "error": "Contract not found"
  }
  ```

- Invalid payload (400 Bad Request):
  ```json
  {
    "error": "Invalid payload"
  }
  ```

- Internal server error (500 Internal Server Error):
  ```json
  {
    "error": "Internal server error"
  }
  ```

Additionally, other error scenarios like invalid URL parameters or database errors may occur, and appropriate error responses will be returned.