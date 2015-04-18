
# mcfs-service

`mcfs-service` can be considered as the core of McFS framework that provides a user with access to multiple cloud storage accounts and further. The service at present exposes an McFS REST api (v1) through which other software components including `mcfs-sync` and `mcfs-view-*` interacts with it.

## Installation
Install `mcfs-service` directly by using the gem command:

    $ gem install mcfs-service

## Running
To start the service, run

    $ mcfs-service

For more command line options, refer man page (add later)...
Refer the [[design page|Design]] for further information.
