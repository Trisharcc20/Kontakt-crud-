# Kontakt · Contact manager

A Flask API for creating, finding and editing contacts in SQLite. The interface design and stylesheet are included alongside the API. The easiest way to try the current version is to query the API directly.

## Run locally

In a virtual environment, from the repository root, run

```sh
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open [all contacts](http://127.0.0.1:5000/api/contacts) or [search for Developer](http://127.0.0.1:5000/api/contacts?search=Developer). On startup, the app creates the tables and inserts three sample contacts if the table is empty.

## Try the API

```sh
curl -X POST http://127.0.0.1:5000/api/contacts \
  -H "Content-Type: application/json" \
  -d '{"name":"Sam Roy","email":"sam@example.org","role":"Designer"}'
```

Submit the same email again to see the duplicate check return HTTP 409. Use sample data only. This local demo has no login.

| Method | Route | Behaviour |
| --- | --- | --- |
| GET | `/api/contacts?search=Sam` | Search names, emails and roles |
| POST | `/api/contacts` | Add a contact with a name and unique email |
| GET | `/api/contacts/<id>` | Retrieve one contact |
| PUT | `/api/contacts/<id>` | Edit a contact |
| DELETE | `/api/contacts/<id>` | Remove a contact |

## Frontend status

[app.py](app.py) expects `templates/index.html`. To preview the layout locally, copy [index.html](index.html) there and [style.css](style.css) to `static/css/style.css`. The referenced `static/js/app.js` is missing from this snapshot, so the interactive controls still need to be wired to the API.

[MIT license](LICENSE)
