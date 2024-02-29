### `Docker Compose`
```yaml
# kinma.yaml #

version: '3.8'

services:
  kinma:
    restart: always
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
    volumes:
      - /path/on/HOST:/path/in/CONTAINER
```
```
sudo docker-compose -f kinma.yaml up
```
*`insert`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)