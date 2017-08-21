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

