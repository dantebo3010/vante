# Talk to the container runtime through the docker CLI

vante shells out to the `docker` CLI (binary configurable, for example `podman`) instead of using the Docker Engine API. This uses the analyst's Docker context automatically (Docker Desktop, OrbStack, Colima, remote hosts), supports Podman without extra code, and lets every evidence record carry the exact command that produced it.
