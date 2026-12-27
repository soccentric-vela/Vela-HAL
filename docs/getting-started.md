# Getting started

## Prerequisites

- Docker, usable without sudo (`make docker-install` checks this)
- GNU Make
- For deployment: SSH access to the board (`HAL_SSH_USER`, `HAL_SSH_PASS`)

## Build

```sh
make setup
make build
```

## Run

```sh
make run-a IP_A=<board address>
```

## Test

```sh
make test
```

Checks: `make cppcheck`, `make format`.

## Troubleshooting

- The older overview mentions `make run`, but the Makefile has only `run-a` and `run-b`.
- `.gitignore` lists `docs/`, so files in this folder are not picked up by git by default.
