# Vela-HAL

## Overview

Vela-HAL is a C++ hardware abstraction and test library for the Qualcomm QCS6490 and its peripherals. It also holds the protobuf contracts in `protos/`, and is cross-built for ARM64 in Docker.

## How it fits

![How Vela-HAL fits in](docs/diagrams/system.drawio.svg)

Vela-Client builds against it, Vela-Server and Vela-PySDK generate code from its protos, and meta-vela has a recipe that builds it into the image.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
