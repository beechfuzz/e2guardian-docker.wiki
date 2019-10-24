All E2Guardian files are contained within the `/app` directory in the container.  This makes managing it very simple.

### E2Guardian files/directories:
Path | Description
--|--
`/app/e2guardian/`  | Contains all files and directories for E2Guardian 
`/app/e2guardian/config/`| Contains all E2Guardian configuration files and lists
`/app/e2guardian/config/e2guardian.conf`| Main E2Guardian configuration file
`/app/e2guardian/config/examplef1.story`| Storyboard file for the default filtergroup
`/app/e2guardian/config/e2guardianf1.conf`|Config file for the default filtergroup
`/app/e2guardian/config/lists/`|Contains all of the E2Guardian lists
`/app/e2guardian/config/ssl/`| Contains all of the SSL certs and keys for [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM)
`/app/e2guardian/config/ssl/generatedcerts/`|Contains all of the upstream SSL certs used for [MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM)
`/app/e2guardian/config/ssl/servercerts/`|Contains all of the SSL certs created during the build process



### My added files/directories:
Path | Description
--|--
[`/app/sbin/enablesslmitm.sh`](#appsbinenablesslmitmsh)|A tool I created that lets you easily toggle [SSL MITM](https://github.com/beechfuzz/e2guardian-docker/wiki/SSL-MITM) on/off
[`/app/sbin/entrypoint.sh`](#appsbinentrypointsh)|Container entrypoint script that prepares the environment and starts E2Guardian

&nbsp;

## `/app/sbin/enablesslmitm.sh`
This script lets you easily toggle SSL MITM without the user having to directly edit any configuration files.

    Usage: enablesslmitm.sh -g [-b] 
           enablesslmitm.sh -d 
           enablesslmitm.sh -D [-b]  
           enablesslmitm.sh -h 
 
     -b, --backup           Backup any certs that are present before overwriting/deleting them
     -d, --disable          Disable SSL MITM
     -D, --disable-delete   Disable SSL MITM and delete any certs that are present
     -g, --generate         Generate new SSL certs \(overwrites previous ones\)
     -h, --help             Display this help menu

When using the `-b` parameter, a .tar.gz file is created in `/app/e2guardian/config/ssl/backup`.

To use this tool when directly inside the container: `/app/sbin/enablesslmitm.sh`

To use this tool from the host: `docker exec -it e2guardian /app/sbin/enablesslmitm.sh && docker restart e2guardian`

### Example uses:

|Description|<div style="width:1000px">Command</div>|
---|---
Enable SSL MITM|`/app/sbin/enablesslmitm.sh`
Enable & create new certs in `/app/e2guardian/config/ssl/servercerts/` <br>(will overwrite any existing certs)|`/app/sbin/enablesslmitm.sh -g`
Enable & backup all existing certs before creating new ones|`/app/sbin/enablesslmitm.sh -g -b`
Disable SSL MITM|`/app/sbin/enablesslmitm.sh -d`
Disable & delete all certs in `/app/e2guardian/config/ssl/servercerts/`|`/app/sbin/enablesslmitm.sh -D` 
Disable & backup all existing SSL certs in `/app/e2guardian/config/ssl/`<br>`servercerts/` before deleting them|`/app/sbin/enablesslmitm.sh -D -b`


&nbsp;

## `/app/sbin/entrypoint.sh`
This is the [Entrypoint](https://docs.docker.com/engine/reference/builder/#entrypoint) for the container; it's the first thing that is ran when the container is started.  It is created during the build-phase of the Dockerfile, and is responsible for:

* Setting the UID/GID of the e2guardian user account
* Ensuring the `/app/e2guardian/config` directory is not empty
* Removing any existing `.pid` file that could prevent e2guardian from starting
* Ensuring correct ownership and permissions of all files in the `/app` directory
* Starting E2Guardian

