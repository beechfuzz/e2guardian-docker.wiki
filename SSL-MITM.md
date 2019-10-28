**SSL MITM is enabled by default** in this container.  You can find more info on how SSL MITM works [here](https://github.com/e2guardian/e2guardian/wiki/MITM---Filtering-HTTPS) and [here](https://github.com/e2guardian/e2guardian/blob/v5.3/notes/ssl_mitm).

# Disabling SSL MITM

If you want to disable it, then you have a few options: 

## Option 1: 
You can run the Docker container with the `-e E2G_MITM=off` argument in the `docker run` command.  This will run the docker container with SSL MITM disabled.

## Option 2:
If the container already exists and is running, then you can use the [`e2g-mitm.sh`](https://github.com/beechfuzz/e2guardian-docker/wiki/Important-Files-and-Directories#appsbine2g-mitmsh) tool to enable it.  

From the host:

    docker exec -it e2guardian e2g-mitm.sh -d && docker restart e2guardian

# Enabling SSL MITM

If SSL MITM is currently disabled for whatever reason, then you can enable it by running the following command from your host:

    docker exec -it e2guardian e2g-mitm.sh -e && docker restart e2guardian

You can find more information about `e2g-mitm.sh` [here](https://github.com/beechfuzz/e2guardian-docker/wiki/Important-Files-and-Directories#appsbine2g-mitmsh).