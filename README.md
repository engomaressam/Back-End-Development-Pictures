# Back-End-Development-Pictures

[![tests](https://github.com/engomaressam/Back-End-Development-Pictures/actions/workflows/tests.yml/badge.svg)](https://github.com/engomaressam/Back-End-Development-Pictures/actions/workflows/tests.yml)

A Flask REST service that keeps the pictures of a band's past concerts. It is one of three services of the band
website I built for the capstone of IBM's Back-End Development Professional Certificate:

| Service | What it does | Deployed to (in the course lab) |
|---|---|---|
| **Get Pictures** (this repository) | pictures of past concerts, Flask | IBM Code Engine |
| [Get Songs](https://github.com/engomaressam/Back-End-Development-Songs) | song lyrics, Flask + MongoDB | Red Hat OpenShift |
| [Main site](https://github.com/engomaressam/Back-end-Development-Capstone) | the Django website that shows both | Kubernetes |

The main site's repository has a Docker Compose file that runs all three on one machine.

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

The pictures are kept in memory, loaded from `backend/data/pictures.json` at start-up, so changes last until the
service restarts. The ten sample pictures come with IBM's template and point to placeholder images on
dummyimage.com.

## Run and test

```bash
FLASK_APP=app flask run --debugger --reload   # http://127.0.0.1:5000
pytest                                        # 11 tests in tests/test_api.py
```

The pinned Flask is 2.1.2, which has no `--app` option, so the app is named with `FLASK_APP`.

Or in Docker, on port 3000 as on Code Engine:

```bash
docker build -t pictures .
docker run -p 3000:3000 pictures
curl localhost:3000/picture/1
```

GitHub Actions runs the 11 tests on Python 3.9 at each push, then builds the image, starts it and calls the API
(`.github/workflows/tests.yml`).

## License

Apache-2.0 (`LICENSE`), the licence of IBM Developer Skills Network's starter template.
