SSL MITM is enabled by default in this container.  You can find more info on how SSL MITM works [here](https://github.com/e2guardian/e2guardian/wiki/MITM---Filtering-HTTPS) and [here](https://github.com/e2guardian/e2guardian/blob/v5.3/notes/ssl_mitm).

# Disabling SSL MITM

If you want to disable it, then you have two options: 

## Option 1: 
You can manually `build` the Docker image with the Dockerfile and include the `SSLMITM=off` argument in the command, like so:
    
    docker build -t e2guardian --build-arg SSLMITM=off .

This will build the docker image with SSL MITM disabled.

## Option 2:
If the container already exists and is running, then you can run this one command from your host to disable SSL MITM:

    docker exec -it e2guardian /app/sbin/enablesslmitm.sh -d && docker restart e2guardian

# Enabling SSL MITM

If SSL MITM is currently disabled for whatever reason, then you can enable it by running the following command from your host:

    docker exec -it e2guardian /app/sbin/enablesslmitm.sh && docker restart e2guardian

**WARNING:** This will overwrite all SSL certs in the `/app/e2guardian/config/ssl/servercerts` directory.  If you had previously installed the public key Root CA certs from the `/app/e2guardian/config/ssl/servercerts` directory onto any clients, those certs will no longer be used.  You will have to re-install the newly generated public key Root CA certs onto each client.