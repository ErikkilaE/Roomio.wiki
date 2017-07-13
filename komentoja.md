
Example commands for testing API.

To see also HTTP response headers, add option `-i`


Get list of rooms
``` bash
curl -s -XGET http://localhost:3000/api/rooms
```

Get room by id
``` bash
curl -s -XGET http://localhost:3000/api/rooms/2
```

Get list of reservations
``` bash
curl -s -XGET http://localhost:3000/api/reservations
```

Get reservation by ID
``` bash
curl -s -XGET http://localhost:3000/api/reservations/2
```

Add new room:

``` bash
curl -s -XPOST -H 'Content-Type: application/json' http://localhost:3000/api/rooms -d '{"Name": "Kyklooppi", "Capacity": 10, "Features": ["Projektori"], "Floor": 3}'
```

Try same kind of command with /api/reservations, etc.
