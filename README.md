# Flask Full CRUD API — Event Management

A simple RESTful API built with Flask that manages events in memory,
supporting full CRUD operations (Create, Read, Update, Delete).

## Purpose

This API simulates a basic event management system. It demonstrates:
- RESTful route design using `@app.route()`
- JSON request handling with `request.get_json()`
- In-memory data persistence (no database)
- Proper HTTP status codes and structured JSON responses

## Setup

```bash
pip install flask
python app.py
```

The server runs at `http://localhost:5000`.

## Routes

### `GET /`
Returns a welcome message.

**Response (200):**
```json
{ "message": "Welcome to the Event Management API" }
```

### `GET /events`
Returns all events.

**Response (200):**
```json
[
  { "id": 1, "title": "Tech Meetup" },
  { "id": 2, "title": "Python Workshop" }
]
```

### `POST /events`
Creates a new event.

**Request body:**
```json
{ "title": "Hackathon" }
```

**Response (201):**
```json
{ "id": 3, "title": "Hackathon" }
```

**Error (400)** — if `title` is missing:
```json
{ "error": "Missing required field: title" }
```

### `PATCH /events/<id>`
Updates the title of an existing event.

**Request body:**
```json
{ "title": "Hackathon 2025" }
```

**Response (200):**
```json
{ "id": 3, "title": "Hackathon 2025" }
```

**Error (404)** — if the event doesn't exist:
```json
{ "error": "Event with id 99 not found" }
```

### `DELETE /events/<id>`
Removes an event.

**Response (200):**
```json
{ "message": "Event 2 deleted successfully" }
```

**Error (404)** — if the event doesn't exist:
```json
{ "error": "Event with id 99 not found" }
```

## Design Notes

- **Input validation**: POST and PATCH both check for a `title` field
  and return `400` if missing, protecting the API from bad data.
- **Duplicate logic**: A `find_event()` helper centralizes the
  id-lookup pattern used by both PATCH and DELETE.
- **Not found handling**: PATCH and DELETE return `404` with a clear
  message when the id doesn't match any event.
- **Scale**: Logic is kept in small, focused functions so it can be
  split into modules or backed by a real database later.
