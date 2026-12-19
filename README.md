# Deschutes Design Group LLC Cloud Server

![Build Status](https://codebuild.us-west-2.amazonaws.com/badges?uuid=eyJlbmNyeXB0ZWREYXRhIjoidGR5T3JCV2xnSlVjdW56MHJZTy9aL2luMmNYelpoWlRKdWw0OHJ2ZFdEU0pVM1lEcWROQ252OTVVdnhQZk1JVVAwdlMzMS9Lc1hOS09BS3Q3K21SSG4wPSIsIml2UGFyYW1ldGVyU3BlYyI6ImxlMWM1RHV2Y0ZhdzBBeGEiLCJtYXRlcmlhbFNldFNlcmlhbCI6MX0%3D&branch=master)

A Node.js application that runs a [Parse Server](https://parseplatform.org) API backed by MongoDB, together with the Parse Dashboard. It provides backend services for PERSCOM and other Deschutes Design Group web and mobile applications, and is built for deployment on Amazon Web Services.

## Features

- Parse Server API, mounted at `/parse` by default
- Parse Dashboard for managing the PERSCOM Cloud Integration app
- Static assets served from `/public`
- Health check endpoint at `/status`
- Optional Parse Cloud Code from `cloud/cloud.js`
- PM2 process file for clustered production runs
- Docker image, AWS CodeBuild build spec and AWS Elastic Beanstalk configuration

## Requirements

- Node.js 8 or later
- MongoDB
- Docker (optional)

## Installation

```bash
npm install
npm start
```

The API listens on port `1337` and the dashboard on port `4040` by default.

## Configuration

The server is configured with environment variables:

| Variable               | Description                                    | Default                          |
| ---------------------- | ---------------------------------------------- | -------------------------------- |
| `PERSCOM_URI`          | MongoDB connection string (or `MONGODB_URI`)   | `mongodb://localhost:27017/dev`  |
| `PERSCOM_APP_ID`       | Parse application ID                           |                                  |
| `PERSCOM_MASTER_KEY`   | Parse master key                               |                                  |
| `PERSCOM_FILE_KEY`     | Parse file key                                 |                                  |
| `PERSCOM_SERVER_URL`   | Public URL of the Parse API                    | `http://localhost:1337/parse`    |
| `PERSCOM_MOUNT`        | Path the Parse API is mounted on               | `/parse`                         |
| `PERSCOM_CLOUD`        | Path to the Cloud Code file                    | `cloud/cloud.js`                 |
| `PERSCOM_PRODUCTION`   | Marks the app as production in the dashboard   | `false`                          |
| `PORT`                 | API port                                       | `1337`                           |
| `PARSE_DASHBOARD_PORT` | Dashboard port                                 | `4040`                           |

Keep keys and other secrets in environment variables; do not commit them to the repository.

## Docker

### Building

```bash
docker build -t cloud-server .
```

### Running

```bash
docker run -d --name cloud-server -p 80:1337 \
  -e PERSCOM_URI=mongodb://<host>:27017/<database> \
  -e PERSCOM_APP_ID=<app id> \
  -e PERSCOM_MASTER_KEY=<master key> \
  cloud-server
```

### Stopping

```bash
docker stop cloud-server
```

### Inspecting the Node.js runtime

```bash
docker exec -it cloud-server pm2 show cloud-server
```

### Removing a container

```bash
docker rm <container id|name>
```

## Support

For support, visit [deschutesdesigngroup.com](https://deschutesdesigngroup.com). For PERSCOM, see [perscom.io](https://perscom.io) and [docs.perscom.io](https://docs.perscom.io).

## License

Released under the MIT License. Copyright (c) Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md).
