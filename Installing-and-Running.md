# Installing E2Guardian

By default, this image installs E2Guardian with [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) **enabled**.  There are two methods to installing this container: automatically via Docker Hub or manually via Dockerfile.

## Docker Hub Installation (automatic)

Automatic install via Docker Hub is the simplest; just run:

    docker pull beechfuzz/e2guardian

In actuality, it's not necessary to run `docker pull`.  This is because when you [run the container](https://github.com/beechfuzz/e2guardian-docker/wiki/_new#running-e2guardian), Docker will automatically pull the `beechfuzz/e2guardian` image if hasn't already been pulled.

## Dockerfile (manual)

Manually building is simple as well and allows greater control.  All you need to do is download the [Dockerfile](https://github.com/beechfuzz/e2guardian-docker/blob/master/Dockerfile) and run the following command:

    docker build -t beechfuzz/e2guardian [build_args] <folder_containing_Dockerfile>

Replace `<folder_containing_Dockerfile>` with the path to the **folder** that has the Dockerfile.  DO NOT USE THE FULL PATH TO THE DOCKERFILE.

Replace `[build_args]` with any build_args that you want to include.  More info [below](#build_args).

### [build_args]

Build_args allow you to customize the installation and are entirely optional.  Below is a list of possible build_args:

Argument |Meaning 
-|-
`--build-arg SSLMITM=no`|Install E2Guardian with [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) disabled.
`--build-arg FILEBROWSER=yes`|Also install [Filebrowser](https://github.com/beechfuzz/e2guardian-docker/wiki/Filebrowser) web-GUI.  Adds about 40MB to the size of the image.

Building from the Dockerfile without any [build_args] would be equivalent to running `docker pull beechfuzz/e2guardian`.  

&nbsp;

# Running E2Guardian

Running E2Guardian is straight-forward; the command syntax is:

    docker run -d --name="e2guardian" \
        [arguments] \
        beechfuzz/e2guardian

### [arguments]
At a minimum, you should include the following arguments:

Argument |Meaning
-|-
`-v /path/to/config:/app/e2guardian/config`|Make config files and lists [persistent](https://github.com/beechfuzz/e2guardian-docker/wiki/Persistence-and-Volumes)
`-v /path/to/log:/app/e2guardian/log`| Make logs persistent
`-p ####:8080`| Forwards traffic on port #### from the host to port 8080 on the container.

Additional optional arguments include:

Argument |Meaning
-|-
`-e PUID=####`| Specify UID to use inside the container.  [More info](https://github.com/beechfuzz/e2guardian-docker/wiki/PUID-&-PGID).
`-e PGID=####`| Specify GID to use inside the container.  [More info](https://github.com/beechfuzz/e2guardian-docker/wiki/PUID-&-PGID).
`-e E2G_MITM=disable`| Start the container with [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) disabled.
`--dns=<IP_ADDR>`| Allows you specify a DNS server for the container to use.
`--restart=unless-stopped`|Ensures the container restarts automatically if there's a failure.

Here's an example `docker run` command:

    docker run -d --name="e2guardian" \
        -v /opt/docker/volumes/e2g/config:/app/e2guardian/config \
        -v /opt/docker/volumes/e2g/log:/app/e2guardian/log \
        -p 8080:8080 \
        -e PUID=1234 \
        -e PGID=1234 \
        --dns=10.20.30.40
        --dns=1.1.1.1
        --dns=1.0.0.1
        --restart=unless-stopped \
    beechfuzz/e2guardian

The example command above:
* Maps `/opt/docker/volumes/e2g/config` and `/opt/docker/volumes/e2g/log` on the host machine to `/app/e2guardian/config` and `/app/e2guardian/log` in the container, respectively.
* Forwards port 8080 traffic from the host to port 8080 on the container
* Modifies the UID and GID of the user in the container that runs the `e2guardian` process
* Configures the container's DNS to use 10.20.30.40, 1.1.1.1, and 1.0.0.1
* Forces the container to restart if it fails or crashes

#### Filebrowser
If you installed [Filebrowser](https://github.com/beechfuzz/e2guardian-docker/wiki/Filebrowser), then you should also include these arguments as well:

Argument|Meaning 
-|-
`-v /path/to/filebrowser/config:/app/filebrowser/config`|Make Filebrowser config files persistent
`-v /path/to/filebrowser/log:/app/filebrowser/log`| Make Filebrowser logs persistent
`-p ####:80`| Port forward from port #### on host to port 80 on the container.

Optional Filebrowser arguments include:

Argument|Meaning 
-|-
`-e FILEBROWSER_ADDR="<IP_ADDR>"`|Tell Filebrowser to listen on the interface configured for <IP_ADDR>.  Default is 0.0.0.0 (all interfaces).
`-e FILEBROWSER_PORT="<PORT>"`|Tell Filebrowser to listen on port <PORT>.  Default is 80.
`-e FILEBROWSER_ROOT="/path"`|Specify the root folder that Filebrowser will display in the browser.  Default is "/app/e2guardian/config"
`-e FILEBROWSER_DB="/path/to/db/file.db"`|Specify the path to .db file that Filebrowser will use.  Default is "/app/filebrowser/config/database.db"
`-e FILEBROWSER_LOG="/path/to/filebrowser.log"`|Specify the path to the Filebrowser log.  Default is "/app/filebrowser/log/filebrowser.log"
