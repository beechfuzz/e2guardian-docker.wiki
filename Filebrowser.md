This Docker image has the ability to install a web-GUI  called [Filebrowser](https://filebrowser.xyz), which will allow you to edit E2Guardian `/app/e2guardian/config` files from your browser.  

### Enabling Filebrowser

To enable Filebrowser, you will need to manually build the image with `--build-arg FILEBROWSER=yes` in your `docker build` command, like so:

    docker build -t beechfuzz/e2guardian --build-arg FILEBROWSER=yes <path_to_Dockerfile_folder>

**Note:** This will add about 40MB to the size to the size of the image.

After building it, create the container with following included arguments:

|Argument |Meaning 
-|-
|`-v /path/to/filebrowser/config:/app/filebrowser/config`|Make Filebrowser config files persistent
|`-v /path/to/filebrowser/log:/app/filebrowser/log`| Make Filebrowser logs persistent
|`-p ####:80`| Port forward from port #### on host to port 80 on the container.

Your complete `docker run` command could look something like this:

    docker run -d --name="e2guardian" \
        -v /opt/docker/volumes/e2g/config:/app/e2guardian/config \
        -v /opt/docker/volumes/e2g/log:/app/e2guardian/log \
        -v /opt/docker/volumes/filebrowser/config:/app/filebrowser/config \
        -v /opt/docker/volumes/filebrowser/log:/app/filebrowser/log \
        -p 8080:8080 \
        -p 8675:80 \
        -e PUID=1234 \
        -e PGID=1234 \
        --restart=unless-stopped \
        beechfuzz/e2guardian

The example command above maps 4 different volumes, forwards port 8080 from the host to port 8080 on the container, forwards port 8675 on the host to port 80 on the container, maps '1234' as the UID and GID, and causes the container to restart if it's not explicitly stopped by the user.

### Filebrowser Files

When enabled, you will have the following Filebrowser related files:

Path | Description
--|--
`/app/sbin/filebrowser`|The main Filebrowser executable
`/app/filebrowser/config/`|Filebrowser config directory
`/app/filebrowser/config/.filebrowser.json`|Filebrowser config file
`/app/filebrowser/config/database.db`|Filebrowser database
`/app/filebrowser/log/filebrowser.log`|Filebrowser log file


### Accessing Filebrowser

To access Filebrowser, simply open up an internet browser and navigate to `http://<IP>:<PORT>`.  Replace `<IP>` with the IP of your system running the Docker container; replace `<PORT>` with the port number you specified on the left side of the `-p ####:80` argument.

For example, if the IP of your host is 10.20.30.40 and you ran the container with `-p 9999:80`, then you would go to `http://10.20.30.40:9999` in your browser.

The default username and password is `admin`/`admin`.