### `Boot Script`
```bash


```
*`Docker Compose file is required.`
### `Docker Compose`
```yaml
version: '3.8'

services:
  heimir:
    image: lxrbckl/project-heimir:latest
    environment:
      - owner=lxRbckl
      - filepath=data.json
      - users=ala2q6,lxRbckl
      - branch=Project-Heimir-2
      - repository=Project-Heimir
      - guildId=768020237139705857
      - channelId=1210158694919176222
      - applicationId=1210158481483763712
      - tokenDiscord=
      - tokenOctokit=
```
*`Why this particular method is important; explain overriding default variables is available; if this is your first time using docker, then you may have to preface this by running the command docker login; be sure to make all of these files executable`*

---

### [`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)