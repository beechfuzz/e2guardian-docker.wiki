## Data Persistence

The data on a container does not persist when that container no longer exists. Therefore, we use volumes to enable persistent data within our containers. You add a volume to a container via the `-v` parameter. The syntax for the parameter is:

    -v /host/path:/container/path

`/host/path` is the path on the local host machine where you want the Docker volume to reside, and can be anywhere you want as long as the user account that is running the Docker daemon can read/write to it (more info in the '[PUID & PGID](https://github.com/beechfuzz/e2guardian-docker/wiki/PUID-&-PGID)' page).

`/container/path` is the path inside of the container that will be made available to the local host.  

Let's say you want the `/app/e2guardian/config` volume in the container to be available at `/docker/volumes/e2g/config` on the host. You would add the following `-v` parameter to your `docker run` command:

    -v /docker/volumes/e2g/config:/app/e2guardian/config

The relevant paths for this container are discussed below.

&nbsp;

## Relevant Volumes

### `/app/e2guardian/config`

This is the location for all of the E2Guardian configuration files and lists. Enabling this volume will allow you to make configuration changes without having to create a shell directly into the container.

### `/app/e2guardian/log`

This container also has an `/app/e2guardian/log` volume where the `access.log` file resides. This volume is not necessary, but it is convenient to be able to access the log from within the host machine without having to shell directly into the container.