# Installing E2Guardian

By default, this image installs E2Guardian with [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) **enabled**.  There are two methods to installing this container: automatically via Docker Hub or manually via Dockerfile.

## Docker Hub Installation (automatic)

Automatic install via Docker Hub is the simplest; just run:

    docker pull beechfuzz/e2guardian

In actuality, it's not necessary to run `docker pull`.  This is because when you [run the container](https://github.com/beechfuzz/e2guardian-docker/wiki/_new#running-e2guardian), Docker will automatically pull the `beechfuzz/e2guardian` image if hasn't already been pulled.

## Dockerfile (manual)

Manually building is simple as well and allows greater control.  All you need to do is download the [Dockerfile](https://github.com/beechfuzz/e2guardian-docker/blob/master/Dockerfile) and run the following command:

    docker build -t beechfuzz/e2guardian <folder_containing_Dockerfile>

Replace `<folder_containing_Dockerfile>` with the path to the **folder** that has the Dockerfile.  DO NOT USE THE FULL PATH TO THE DOCKERFILE.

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
`-v /path/to/config:/config`|Make config files and lists [persistent](https://github.com/beechfuzz/e2guardian-docker/wiki/Persistence-and-Volumes)
`-v /path/to/log:/app/log`| Make logs persistent
`-p ####:8080`| Forwards traffic on port #### from the host to port 8080 on the container.

Additional optional arguments that directly affect E2Guardian are:

Argument |Meaning
-|-
`--dns=<IP_ADDR>`| Allows you specify a DNS server for the container to use.
`-e PUID=####`| Specify UID to use inside the container.  [More info](https://github.com/beechfuzz/e2guardian-docker/wiki/PUID-&-PGID).
`-e PGID=####`| Specify GID to use inside the container.  [More info](https://github.com/beechfuzz/e2guardian-docker/wiki/PUID-&-PGID).
`-e E2G_MITM=off`| Start the container with [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) off.
`--restart=unless-stopped`|Ensures the container restarts automatically if there's a failure.

Here's an example `docker run` command:

    docker run -d --name="e2guardian" \
        -v /opt/docker/volumes/e2g/config:/config \
        -v /opt/docker/volumes/e2g/log:/app/log \
        -p 8080:8080 \
        -e PUID=1234 \
        -e PGID=1234 \
        --dns=10.20.30.40 \
        --dns=1.1.1.1 \
        --dns=1.0.0.1 \
        --restart=unless-stopped \
    beechfuzz/e2guardian

The example command above:
* Maps `/opt/docker/volumes/e2g/config` and `/opt/docker/volumes/e2g/log` on the host machine to `/config` and `/app/log` in the container, respectively.
* Forwards port 8080 traffic from the host to port 8080 on the container
* Modifies the UID and GID of the user in the container that runs the `e2guardian` process
* Configures the container's DNS to use 10.20.30.40, 1.1.1.1, and 1.0.0.1
* Forces the container to restart if it fails or crashes

#### <u>Filebrowser</u>
To run [Filebrowser](https://github.com/beechfuzz/e2guardian-docker/wiki/Filebrowser), you must include the following arguments:

Argument|Meaning 
-|-
`-e FILEBROWSER=on` | Turns on Filebrowser.  Default is `off`.
`-p HOST_PORT:FILEBROWSER_PORT`| Port forward `HOST_PORT` traffic on the host to `FILEBROWSER_PORT` on the container.  Replace `FILEBROWSER_PORT` with the port number that Filebrowser will be listening on.  Replace `HOST_PORT` with the port number that you want the host system to listen on.  By default, `FILEBROWSER_PORT` is `80`.

Optional Filebrowser arguments include:

Argument|Meaning 
-|-
`-e FILEBROWSER_ADDR="IP_ADDR"` | Makes Filebrowser listen on the container interface associated with `IP_ADDR`.  Default is `0.0.0.0` (all interfaces).
`-e FILEBROWSER_PORT=PORT` | Makes Filebrowser listen on port `PORT`.  Default is `80`.
`-e FILEBROWSER_ROOT=/PATH/TO/DIR` | The top folder (`/PATH/TO/DIR`) that Filebrowser will start displaying files from.  Default is `/config`.
`-e FILEBROWSER_DB=/PATH/TO/database.db` | Location of the `database.db` file.  Default is `/config/filebrowser/database.db`
`-e FILEBROWSER_LOG=/PATH/TO/filebrowser.log` | Location of `filebrowser.log` file.  Default is `/app/log/filebrowser.log`.

#### <u>Nweb</u>
To run [Nweb](https://github.com/beechfuzz/e2guardian-docker/wiki/Nweb), you must include the following arguments:

Argument|Meaning 
-|-
`-e NWEB=on` | Turns on Nweb.  Default is `off`.
`-p HOST_PORT:NWEB_PORT`| Port forward `HOST_PORT` traffic on the host to `NWEB_PORT` on the container.  Replace `FILEBROWSER_PORT` with the port number that Nweb will be listening on.  Replace `HOST_PORT` with the port number that you want the host system to listen on.  By default, NWEB_PORT is `81`.

Optional Nweb arguments include:

Argument|Meaning 
-|-
`-e NWEB_PORT=PORT` | Makes Nweb listen on port `PORT`.  Default is `81`.
