# @creative-x-lab/n8n-nodes-17track

n8n community node for [17TRACK](https://www.17track.net/) — cross-border e-commerce order
tracking for 3500+ carriers.

## Screenshots

Workflow execution (manual trigger → 17TRACK):

![Workflow execution](https://raw.githubusercontent.com/electroluxcode/n8n-nodes-17track/main/docs/images/workflow-execution.png)

Node output — structured `accepted` / `rejected` variables with full tracking details:

![Node output](https://raw.githubusercontent.com/electroluxcode/n8n-nodes-17track/main/docs/images/output-variables.png)

## Operations

Official API doc (11 endpoints): https://asset.17track.net/api/document/v2.4_zh/index.html

- **Register Trackings** — register up to 40 tracking numbers for automatic tracking by 17TRACK
- **Get Tracking Details** — get current tracking details for up to 40 registered tracking numbers
- **List Trackings** — list registered shipments with status and pagination filters
- **Get Quota** — get the current tracking and email quota counters
- **Stop Trackings** — stop automatic tracking for up to 40 registered tracking numbers
- **Restart Trackings** — restart automatic tracking for up to 40 stopped tracking numbers
- **Delete Trackings** — permanently delete up to 40 registered tracking numbers
- **Push Trackings** — queue a webhook push of the latest tracking results
- **Change Carrier** — change the carrier of registered tracking numbers
- **Update Tracking Info** — update the metadata of registered tracking numbers
- **Get Realtime Tracking Details** — query a single tracking number against carriers in real time

## Credentials

`17TRACK API` credential with the API key from
[17TRACK API Settings](https://api.17track.net/admin/settings). The key is sent in the
`17token` header.

## Installation (community node)

Install via n8n **Settings → Community Nodes** with the package name:

```
@creative-x-lab/n8n-nodes-17track
```

## Usage example

1. Add the **17TRACK** node and select your `17TRACK API` credential.
2. To register a shipment, set **Resource → Tracking**, **Operation → Register** and fill in
   **Tracking Numbers** (one or more numbers, comma or newline separated):

   ```
   4PX3003131010785CN
   ```

3. To get the tracking details, set **Resource → Tracking**,
   **Operation → Get Tracking Details** with the same tracking number.

Example output (simplified):

```json
{
  "accepted": [
    {
      "number": "4PX3003131010785CN",
      "carrier": 190094,
      "param": null,
      "tag": null,
      "track_info": {
        "shipping_info": {
          "shipper_address": { "country": "CN" },
          "recipient_address": { "country": "US" }
        },
        "latest_status": {
          "status": "Delivered",
          "sub_status": "Delivered_Other"
        }
      }
    }
  ],
  "rejected": []
}
```

The node always returns two top-level arrays — `accepted` and `rejected` — so downstream
nodes can branch on per-number results. Rejected items carry a `code` and `message`
explaining why the number was not accepted (for example, already registered).
