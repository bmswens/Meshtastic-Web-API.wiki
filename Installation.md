## From Docker Hub

### Docker

```bash
docker run \
    -p 5000:5000 \
    --privileged \
    -v ./data:/app/data \
    bmswens/meshtastic-web-api
```

### Docker Compose
```yaml
version: "3.3"
services:
  meshtastic-web-api:
    container_name: meshtastic-web-api
    image: bmswens/meshtastic-web-api:20e9929
    privileged: true
    restart: unless-stopped
    environment:
      MATTERMOST_ENABLED: ${MATTERMOST_ENABLED}
      MATTERMOST_TOKEN: ${MATTERMOST_TOKEN}
      MATTERMOST_WEBHOOK: ${MATTERMOST_WEBHOOK}
    volumes:
      - ${DATA_PATH}:/app/data
```

## From Source