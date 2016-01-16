# Server Management

## GET /servers[:?page]
This route returns all  users currently existing on the system as a paginated result.

### URL Parameters
**`:page`** _(optional)_ — URL querystring indicating which page of pagination to show. e.g. `/servers?page=5`

### Responses
**`HTTP/200`** — Returns paginated result.
```json
{
  "data": [
    {
      "id": 2,
      "uuid": "94545fd1-ae41-43c5-8842-3f5e30465691",
      "uuidShort": "94545fd1",
      "node": 1,
      "name": "Test Server",
      "active": 1,
      "owner": 1,
      "memory": 512,
      "swap": 0,
      "disk": 1024,
      "io": 500,
      "cpu": 0,
      "oom_disabled": 0,
      "ip": "172.28.128.3",
      "port": 25565,
      "service": 1,
      "option": 1,
      "startup": "-Xms128M -Xmx{{SERVER_MEMORY}}M -jar {{SERVER_JARFILE}}",
      "username": "ptdl-testse_z0ute",
      "installed": 1,
      "created_at": "2016-01-12 03:53:22",
      "updated_at": "2016-01-12 03:53:32"
    }
  ],
  "meta": {
    "pagination": {
      "total": 1,
      "count": 1,
      "per_page": 15,
      "current_page": 1,
      "total_pages": 1,
      "links": []
    }
  }
}
```

## POST /servers

## GET /servers/:id[:fields]

## POST /servers/:id/suspend
Suspends a server instance.

## POST /servers/:id/unsuspend
Unsuspends a server instance.

## DELETE /servers/:id[/:force]