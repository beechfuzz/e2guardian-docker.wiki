SSL MITM is enabled by default in this container.  You can find more info on how SSL MITM works [here](https://github.com/e2guardian/e2guardian/wiki/MITM---Filtering-HTTPS) and [here](https://github.com/e2guardian/e2guardian/blob/v5.3/notes/ssl_mitm).

# Disabling SSL MITM

If you want to disable it, then you have two options: 

## Option 1: 
You can manually `build` the Docker image with the Dockerfile and include the `SSLMITM=off` argument in the command, like so:
    
        docker build -t e2guardian --build-arg SSLMITM=off .

This will build the docker image with SSL MITM disabled.

## Option 2:
If the container already exists, then you can just make a few configuration changes.  You can edit these by accessing the container directly (`docker exec -it e2guardian /bin/sh`) and using `vi`, or you can edit them directly on the host at the location that you set up the `/app/config` volume for.
* In `/app/config/e2guardian.conf`, find the line that says `enablessl = on` and change it to `enablessl = off`.
* In `/app/config/e2guardianf1.conf`:
  * Find the line that says `sslmitm = on` and change it to `sslmitm = off`
  * Find the line that says `mitmcheckcert = on` and change it to `mitmcheckcert = off`

Then restart the docker container: `docker restart e2guardian`