# Back-End-Development-Pictures

## Environment Setup

- Repository created from the provided template.
- Environment initialized using `bin/setup.sh`.
- Python version: 3.9.x
- Virtual environment: backend-pics-venv

## About

The **Get Pictures** microservice of a band website, written in Flask for the IBM Back-end Application
Development capstone. It stores the URLs of pictures from the band's past events and serves them as a
RESTful API. It is later deployed to IBM Code Engine (port 3000, see `Dockerfile`).

| Action | Method | Return code | Body | URL endpoint |
|---|---|---|---|---|
| Health | GET | 200 OK | `{"status": "OK"}` | `/health` |
| Count | GET | 200 OK | `{"length": n}` | `/count` |
| List | GET | 200 OK | array of pictures | `/picture` |
| Read | GET | 200 OK, or 404 | one picture | `/picture/{id}` |
| Create | POST | 201 CREATED, or 302 if the id exists | the picture | `/picture` |
| Update | PUT | 200 OK, or 404 | the updated picture | `/picture/{id}` |
| Delete | DELETE | 204 NO CONTENT, or 404 | empty | `/picture/{id}` |

## Run and test

```bash
flask --app app run --debugger --reload     # http://127.0.0.1:5000
pytest                                      # 11 tests in tests/test_api.py
```
