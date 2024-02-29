### `Docker Compose`
```yaml
version: '3.8'

services:
  kinma:
    image: lxrbckl/project-kinma:latest
    environment:
      - tokenDiscord=
      - tokenOctokit=

      - guildId=
      - channelId=
      - applicationId=

      - messageDepth=100

      - settingLink=
      - dataFilePath=
      - reposFilePath=
      - settingFilePath=
      - channelsFilePath=
    restart: always
    volumes:
      - /path/on/HOST:/path/in/CONTAINER
```
```bash

```
*`insert`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)