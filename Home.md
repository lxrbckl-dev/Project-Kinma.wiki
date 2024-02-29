### `Docker Compose`
```yaml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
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
```
```bash

```
*`insert`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)