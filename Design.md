
Development of McFS at present is concentrated for two environments (Desktops and Servers), both running latest versions of Linux distributions like Arch, Ubuntu 15.04, etc. Various components of the McFS framework are:

1. `mcfs-service` that can connect to multiple cloud storage accounts (presently we are concentrated on Dropbox) and present a REST api for its client to access them or further setup advanced configurations.
2. `mcfs-sync` is a service that would connect two `mcfs-service`s running on different machines in a master/slave mode. Additional modes could be added later based on viability and need.
3. `mcfs-view-linuxfuse` is a view service that can mount the local `mcfs-service`'s file system and under a system folder using Linux FUSE.

All the above components at present are planned to be developed and released as Ruby gems.
