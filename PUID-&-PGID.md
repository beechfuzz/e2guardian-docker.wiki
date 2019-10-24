From [linuxserver.io](https://github.com/linuxserver/docker-nzbget#user--group-identifiers):

> When using volumes (`-v` flags) permissions issues can arise between
> the host OS and the container.  We avoid this issue by allowing you to
> specify the user  `PUID`  and group  `PGID`.
> 
> Ensure any volume directories on the host are owned by the same user
> you specify and any permissions issues will vanish like magic.

Basically, if the UID/GID of the account that runs the E2Guardian daemon inside the container doesn't match the UID/GID of the account on the host that owns the volumes, then you may run into permissions issues.  The  `PUID` and `PGID` environment variables fix that by changing the UID and GID of the e2guardian user account inside the container.  Therefore, it's advisable to set the `PUID` and `PGID` variables to the UID and GID of the user on the host that will be owning the volume.  The default in this container is  `PUID=1000`  and  `PGID=1000`.  

To find yours, run the  `id <user>`  command in your host.  Example:

    $ ls -al /docker/volumes/
    drwxr-xr-x 14 root          root          4096 Oct 16 21:01 .
    drwxr-xr-x  3 root          root          4096 Aug 26 19:59 ..
    drwxr-xr-x  4 dockeruser    dockeruser    4096 Oct 18 15:52 e2g

    $ id dockeruser
     uid=1011(dockeruser) gid=1011(dockeruser) groups=1011(dockeruser)

In the output of the first command, you can see that the `dockeruser` account owns the `e2g` folder (which will be used for the volume) on the host.    Running `id dockeruser` outputs the UID and GID.  Therefore, I would add `-e PUID=1011` and `-e PGID=1011` to my `docker run` command, like so:

    docker run -d --name="e2guardian" \
        -v /docker/volumes/e2g/config:/app/e2guardian/config \
        -p 8080:8080 \
        -e PUID=1011 \
        -e PGID=1011 \
        beechfuzz/e2guardian