# Node Management

## GET /nodes[?page=<id>]

## GET /nodes/:id[?fields=<list>]

## GET /nodes/:id/allocations
Returns a listing of all allocations for a node including their availability or assignment.

### Responses
**`HTTP/200`** — successful.
```json
{
  "allocations": [
    {
      "ip": "172.28.128.1",
      "port": 25565,
      "assigned_to": null
    },
    {
      "ip": "172.28.128.1",
      "port": 25566,
      "assigned_to": null
    },
    {
      "ip": "172.28.128.2",
      "port": 25565,
      "assigned_to": null
    },
    . . .
}
```

## POST /nodes

## DELETE /nodes/:id