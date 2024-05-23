# Bilateral Contract Example:

```json
{
  "dataProvider": "/catalog/participants/dataProvider-test-did",
  "dataConsumer": "/catalog/participants/dataConsumer-test-did",
  "serviceOffering": "/catalog/serviceofferings/serviceOffering-test-did",
  "purpose": [
    {
      "purpose": "/catalog/serviceofferings/",
      "piiCategory": []
    }
  ],
  "negotiators": [
    {
      "did": "/catalog/participants/dataConsumer-test-did"
    },
    {
      "did": "/catalog/participants/dataProvider-test-did"
    }
  ],
  "status": "pending",
  "policy": [
    {
      "description": "CAN use data without any restrictions",
      "permission": [
        {
          "action": "use",
          "target": "target/3f8d1b0e-8e2e-4b69-9b1f-089fe2f3e9d7",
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
          "target": "target/7e8a4b6e-3d22-49eb-b0b3-ef7603c6f9d0",
          "constraint": [
            {
              "leftOperand": "dateTime",
              "operator": "lt",
              "rightOperand": "2024-05-23T13:45:35.000Z"
            },
            {
              "leftOperand": "dateTime",
              "operator": "gt",
              "rightOperand": "2024-05-23T13:45:35.000Z"
            }
          ]
        }
      ],
      "prohibition": []
    },
    {
      "description": "CAN use data without any restrictions",
      "permission": [
        {
          "action": "use",
          "target": "target/1c3d1d8a-9e4d-4b29-834e-27b7e54e5d1e",
          "constraint": []
        }
      ],
      "prohibition": []
    }
  ]
}
```