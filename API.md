# Roomio API

## Rooms

### GET /api/rooms

**Get list of rooms.**

On success, returns:
* Status code: 200
* Body: array of all rooms (JSON).

### GET /api/rooms/:id

**Get one room.**

URL parameters:
* **id** - roomId or room's ObjectId

On success, returns:
* Status code: 200
* Body: One room (JSON).

Error, returns:
* _room not found_: status code 404

### POST /api/rooms

**Add new room.**

Body:
* Room

On success, returns:
* Status code: 201
* Body: New room that was inserted to DB.

Error, returns:
* something...

### PUT /api/rooms/:id

**Update room details**

URL parameters:
* **id** - roomId or room's ObjectId

Body:
* Updated room details

On success, returns:
* Status code: 200
* Body: updated room details.

Error, returns:
* **room not found**: status code 404
* **other errors**: status code 500

## Reservations

### GET /api/reservations

**Get list of reservations**

Query params:
* **room** - get reservations of a room.  Room is room's ObjectId.
* **since** - reservations starting from given date.  Value is something
  accepted by Javascript's `new Date(value)`.
* **populate** - populate fields in query. Value is names of fields to
  populate (see: http://mongoosejs.com/docs/populate.html).  Useful values are: _room_

On success, returns:
* Status code: 200
* Body: array of reservations sorted from oldest to newest.  

### GET /api/Reservations/:id

**Get one reservation**

URL parameters:
* **id** - reservation's ObjectId

Query params:
* **populate** - populate fields in query. Value is names of fields to
  populate (see: http://mongoosejs.com/docs/populate.html).  Useful values are: _room_

On success, returns:
* Status code: 200
* Body: One reservation (JSON).

Error, returns:
* **reservation not found**: status code 404

### POST /api/reservations

**Add new reservation**

Body:
* Reservation

On success, returns:
* Status code: 201
* Body: New reservation that was inserted to DB.

Error, returns:
* Status code: 500

### PUT /api/reservations/:id

**Update reservation details**

URL parameters:
* **id** - reservation's ObjectId

Body:
* Updated reservation details

On success, returns:
* Status code: 200
* Body: updated reservation details.

Error, returns:
* **reservation not found**: status code 404
* **other errors**: status code 500
