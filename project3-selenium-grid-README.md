# Selenium Grid Setup (Docker Compose)

A Docker Compose configuration that launches a basic Selenium Grid for browser automation, plus a simple Nginx server for testing.

## How it works

Four containers are defined:

- **selenium-hub** -- the central Selenium Grid hub, exposed on port 4444.
- **chrome-node** -- a Chrome browser node connected to the hub.
- **firefox-node** -- a Firefox browser node connected to the hub.
- **nginx-server** -- a basic Nginx web server (port 8081) serving local static files, used as a simple test target for the browser nodes.

## Usage

```bash
docker-compose up
```

## Notes

This was a basic Docker Compose practice exercise focused on multi-container setup, container networking, and using pre-built images without building custom ones.
