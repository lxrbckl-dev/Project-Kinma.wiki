### `Deployment`
```bash
sudo docker-compose -f docker-compose.yaml pull
```
*`These commands are most effectively ran using a sudo cron job.`*

---

### `Docker Compose`
```yaml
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
*`We assume you name the file docker-compose.yaml.`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)