## Boot Script

*`boot.sh`*

> `variable` **`required?`** `variable purpose`
```sh

#!/bin/bash


externalDataMount=;

reposPath="/data/repos";
channelsPath="/data/channels";
projectPath=;


# check if external data #
if [ -n "$externalDataMount" ]; then

  sudo mount $externalDataMount $projectPath/data;

fi


# if fresh installation #
if [ ! -d "$projectPath$reposPath" ]; then

  sudo mkdir $projectPath$reposPath;
  sudo mkdir $projectPath$channelsPath;

fi


sudo docker-compose -f $projectPath/docker-compose.yaml pull;
sudo docker-compose -f $projectPath/docker-compose.yaml up;

```

---

## Docker Compose

*`docker-compose.yml`*

> `variable` **`required?`** `variable purpose`
```yml

version: '3.8'

services:
  kinma:
    restart: "no"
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
      - /path/on/HOST:/app/data

```

---

## Resources
[`Docker Hub`](https://hub.docker.com/repository/docker/lxrbckl/project-kinma/general)

---