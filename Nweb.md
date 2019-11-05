This Docker image comes pre-installed with a very tiny webserver [Nweb](https://www.ibm.com/developerworks/systems/library/es-nweb/index.html), whose sole purpose is to serve the server's public CA MITM cert keys, making them easier to distribute to clients.  By default, Nweb listens on port 81.

When enabled, Nweb serves the `/app/nweb/index.html` file which contains links to the `/config/ssl/servercerts/cacertificate.crt` and `/config/ssl/servercerts/my_rootCA.der` files for client browsers.

### Enabling Nweb

To enable Nweb, include the following arguments when creating your container:

Argument|Meaning 
-|-
`-e NWEB=on` | Turns on Nweb.  Default is `off`.
`-p HOST_PORT:NWEB_PORT`| Port forward `HOST_PORT` traffic on the host to `NWEB_PORT` on the container.  Replace `FILEBROWSER_PORT` with the port number that Nweb will be listening on.  Replace `HOST_PORT` with the port number that you want the host system to listen on.  By default, NWEB_PORT is `81`.

Optional Nweb arguments include:

Argument|Meaning 
-|-
`-e NWEB_PORT=PORT` | Makes Nweb listen on port `PORT`.  Default is `81`.

Your complete `docker run` command could look something like this:

    docker run -d --name="e2guardian" \
        -v /opt/docker/volumes/e2g/config:/config \
        -v /opt/docker/volumes/e2g/log:/app/log \
        -p 8080:8080 \
        -p 8676:8999 \
        -e NWEB=on \
        -e NWEB_PORT=8999
        -e PUID=1234 \
        -e PGID=1234 \
        --restart=unless-stopped \
        beechfuzz/e2guardian

The example command above maps 2 different volumes, forwards port 8080 from the host to port 8080 on the container, forwards port 8675 on the host to port 80 on the container, turns on Nweb (listening on port 8999), maps '1234' as the UID and GID, and causes the container to restart if it's not explicitly stopped by the user.

### Nweb Files

When enabled, you will have the following Nweb-related files:

Path | Description
--|--
`/app/nweb/nweb.log`|Nweb log file

### Accessing Nweb

To access Nweb, simply open up an internet browser and navigate to `http://IP:HOST_PORT`.  Replace `IP` with the IP of your system running the Docker container; replace `HOST_PORT` with the port number on the host that is configured to listen for Nweb traffic.

For example, if the IP of your host is 10.20.30.40 and you ran the container with `-p 9999:81`, then you would go to `http://10.20.30.40:9999` in your browser.