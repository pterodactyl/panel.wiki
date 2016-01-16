# Location Management

## GET /locations
Returns a listing of all locations currently available on the system as well as associated nodes.

### Responses
**`HTTP/200`** — includes all available locations and associated nodes.

```json
{
  "locations": [
    {
      "id": 1,
      "short": "lo",
      "long": "Local Vagrant Box",
      "created_at": "2016-01-12 03:38:28",
      "updated_at": "2016-01-12 03:38:28",
      "nodes": [
        "1",
        "3"
      ]
    }
  ]
}
```