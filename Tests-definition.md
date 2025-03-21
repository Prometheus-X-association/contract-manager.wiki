## How to run tests

Follow this [link](https://github.com/Prometheus-X-association/contract-manager?tab=readme-ov-file#contract-agent-tests) to run the tests suite.

## Contract agent

| Test Case | Test Description | Prerequisites | Inputs | Expected Outcome |
|-----------|------------------|---------------|--------|------------------|
| #1 | Should update profiles after contract creation | User must be logged in with valid credentials | Contract: `<contract>`, role: `string` | The response status is 201 and the response body contains property '_id'. |
| #2 | Should update profiles after contract updates | User must be logged in with valid credentials | Contract ID: `<createdContractId>`, Contract: `<contract>` | The response status is 200 and the response body contains property '_id'. |
| #3 | Should retrieve the cookie after pinging the server | User must be logged in with valid credentials | N/A | The response status is 200 and the cookie is set in the response headers. |
| #4 | Should create a new contract and update profile | User must be logged in with valid credentials | Contract: `<contract>` | The response status is 201 and the response body contains property '_id'. |
| #5 | Should test policy acceptance | User must be logged in with valid credentials | Policy Data: `<policy>` | The response status is 200 and the response body contains property 'isAcceptable'. |
| #6 | Should test service acceptance | User must be logged in with valid credentials | Profile Id: `<string>`, service Data: { participant: `<string>`, serviceOffering: `<string>`, policies: `<policy[]>` } | The response status is 200 and the response body contains property 'isAcceptable'. |
| #7 | Should test contract acceptance | User must be logged in with valid credentials | Contract Data: `<contract>` | The response status is 200 and the response body contains property 'canAccept'. |
| #8 | Should test contract negotiation | User must be logged in with valid credentials | Contract Data: `<contract>` | The response status is 200 and the response body contains property 'canAccept'. |