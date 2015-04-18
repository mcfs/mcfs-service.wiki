
The first thing that the `mcfs-service` does after command line processing is the generation of a shared secret (key) that it's clients can use to authenticate themselves. The key along with additional run-time configuration is then written to a file (default: $HOME/.mcfs/runtime-<pid>.yml).
