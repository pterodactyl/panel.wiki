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
      "assigned_to": 1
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
    }
  ]
}
```

## POST /nodes
Creates a new node on the system.

### Request Data
```json
{
  "name" => "Wuzzle",
  "location" => 1,
  "public" => 1,
  "fqdn" => "wuzzle.com",
  "scheme" => "https",
  "memory" => 10240,
  "memory_overallocate" => 25,
  "disk" => 204800,
  "disk_overallocate" => -1,
  "daemonBase" => "/srv/daemon-data",
  "daemonListen" => 8080,
  "daemonSFTP" => 2022,
}
```

### Responses
**`HTTP/201`** — returned when the node is created. Returns a `Location` header with a link to the new resource.

**`HTTP/422`** — returned when there is an error with validating the data or the data sent wasn't able to be used (FQDN in use, etc.).

**`HTTP/503`** — returned where there is an error that occurs while attempting to add the node that is unrelated to input data.

## DELETE /nodes/:id