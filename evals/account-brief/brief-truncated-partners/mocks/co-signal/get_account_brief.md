{
  "status": "resolved",
  "field": "account",
  "brief": {
    "ownRecord": {
      "status": "shared",
      "id": "acct_ov01",
      "name": "Ostrevane Logistics",
      "domain": "ostrevane-logistics.example",
      "type": "prospect",
      "openOpportunityCount": 1,
      "openOpportunityValue": 48000
    },
    "partners": {
      "status": "shared",
      "items": [
        {
          "partnershipId": "ptsh_qm01",
          "name": "Quillmoor Analytics",
          "domain": "quillmoor.example",
          "relationship": "customer",
          "tier": "exact",
          "reason": "Quillmoor Analytics has Ostrevane Logistics as a customer.",
          "tags": {
            "items": [
              {
                "id": "ptag_ts01",
                "name": "Tech partner"
              }
            ],
            "count": 1
          }
        },
        {
          "partnershipId": "ptsh_fh01",
          "name": "Fernhollow Cloud",
          "domain": "fernhollow.example",
          "relationship": "prospect",
          "tier": "strong",
          "reason": "Fernhollow Cloud is prospecting Ostrevane Logistics.",
          "tags": {
            "items": [],
            "count": 0
          }
        }
      ],
      "count": 6,
      "truncated": true
    },
    "sharedFields": {
      "status": "shared",
      "items": [
        {
          "partnershipId": "ptsh_qm01",
          "fields": [
            {
              "label": "Industry",
              "value": "Freight and logistics",
              "provenance": {
                "provider": "salesforce",
                "sourceField": "Industry",
                "sourceUpdatedAt": "2026-11-02T09:00:00.000Z",
                "observedAt": "2026-11-28T06:00:00.000Z",
                "mappingVersion": "v3"
              }
            },
            {
              "label": "Employees",
              "value": 1200,
              "provenance": {
                "provider": "salesforce",
                "sourceField": "NumberOfEmployees",
                "sourceUpdatedAt": "2026-11-02T09:00:00.000Z",
                "observedAt": "2026-11-28T06:00:00.000Z",
                "mappingVersion": "v3"
              }
            }
          ],
          "count": 2
        }
      ],
      "count": 1
    },
    "contacts": {
      "status": "shared",
      "items": [],
      "count": 0,
      "truncated": true
    },
    "deals": {
      "status": "not_available"
    },
    "signals": {
      "status": "shared",
      "items": [
        {
          "id": "sig_ov01",
          "type": "account.became_customer",
          "time": "2026-11-20T10:00:00.000Z",
          "partnershipId": "ptsh_qm01"
        }
      ]
    },
    "timeline": {
      "status": "shared",
      "items": [
        {
          "id": "tle_ov01",
          "kind": "note",
          "occurredAt": "2026-11-25T15:30:00.000Z",
          "actor": "Sam Ellery",
          "body": "Met their operations lead at the freight expo.",
          "template": null
        }
      ]
    },
    "plays": {
      "status": "shared",
      "items": [
        {
          "key": "champion-here",
          "partnershipId": "ptsh_qm01",
          "partnerName": "Quillmoor Analytics",
          "title": "Ask Quillmoor Analytics for an introduction",
          "reason": "Quillmoor Analytics has Ostrevane Logistics as a customer and can introduce you."
        },
        {
          "key": "prospect-together",
          "partnershipId": "ptsh_fh01",
          "partnerName": "Fernhollow Cloud",
          "title": "Prospect Ostrevane Logistics together with Fernhollow Cloud",
          "reason": "You and Fernhollow Cloud are both working Ostrevane Logistics."
        }
      ],
      "truncated": true
    },
    "limitations": []
  },
  "truncated": true,
  "creditCharge": 1
}
