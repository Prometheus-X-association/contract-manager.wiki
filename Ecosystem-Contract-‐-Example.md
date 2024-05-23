# Ecosystem Contract Example:

```json
{
  "_id": "65c390b0a5ddede97368ef78",
  "ecosystem": "/catalog/ecosystems/ecosystem-test-did",
  "orchestrator": "/catalog/participants/orchestrator-test-did",
  "rolesAndObligations": [
    {
      "role": "role/0600ee93-c817-408c-b040-be244ea1f827",
      "policies": [
        {
          "description": "MUST describe their organisations and service offerings in a machine readable format and human readable",
          "permission": [
            {
              "action": "join",
              "target": "target/2e7b6c8d-f9a1-4b9e-9d5f-e2c6d7a1bc3f",
              "constraint": [
                {
                  "leftOperand": "machineReadable",
                  "operator": "eq",
                  "rightOperand": true
                }
              ]
            }
          ],
          "prohibition": []
        },
        {
          "description": "MUST respect data set terms & conditions",
          "permission": [
            {
              "action": "join",
              "target": "target/6f8a9b7e-d2c0-4d4f-8b6a-1e3f2bc5f6e4",
              "constraint": [
                {
                  "leftOperand": "dataTermsCompliance",
                  "operator": "eq",
                  "rightOperand": true
                }
              ]
            }
          ],
          "prohibition": []
        }
      ]
    }
  ],
  "status": "signed",
  "serviceOfferings": [
    {
      "participant": "participant/5a2d0c7c-2c6d-4662-bd3d-a9b2b101b4e9",
      "serviceOffering": "serviceOffering/f38d51cb-39d4-4f86-9319-93703c0bd546",
      "policies": [
        {
          "description": "CAN use data without any restrictions",
          "permission": [
            {
              "action": "use",
              "target": "target/c7d2f9b3-a7c8-4f8a-b6e0-f9d89e5a2d7c",
              "constraint": []
            }
          ],
          "prohibition": []
        },
        {
          "description": "MUST use data within a specified time interval",
          "permission": [
            {
              "action": "use",
              "target": "target/c7d2f9b3-a7c8-4f8a-b6e0-f9d89e5a2d7c",
              "constraint": [
                {
                  "leftOperand": "dateTime",
                  "operator": "lt",
                  "rightOperand": ""
                },
                {
                  "leftOperand": "dateTime",
                  "operator": "gt",
                  "rightOperand": ""
                }
              ]
            }
          ],
          "prohibition": []
        }
      ]
    }
  ],
  "members": [
    {
      "participant": "did:participant",
      "role": "participant",
      "signature": "participantSignature",
      "date": "2024-05-23T14:45:39.000Z"
    },
    {
      "participant": "did:orchestrator",
      "role": "orchestrator",
      "signature": "orchestratorSignature",
      "date": "2024-05-23T14:45:39.000Z"
    }
  ],
  "createdAt": "2024-05-23T14:45:39.000Z",
  "updatedAt": "2024-05-23T14:45:39.000Z",
}
```