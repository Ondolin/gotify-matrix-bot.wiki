# Installation using docker

1. Install the docker image using `docker pull ondolin/gotify-matrix-bot:latest`
2. Create a folder and a config.yaml inside it (Take a look at the [config file wiki](https://github.com/Ondolin/gotify-matrix-bot/wiki/Config-file) for more detailed information)
3. Run `docker run --rm -d --name gotify-matrix-bot -v $(pwd):/data:z ondolin/gotify-matrix-bot`