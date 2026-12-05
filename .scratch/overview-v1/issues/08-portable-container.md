# 08: Portable container image

**What to build:** cDashboard ships as a container image that runs on more than a Pi under Portainer: multi-architecture (ARM and x86), with a plain Docker Compose example. The config file is supplied by mounting it, secrets come in as environment variables, and both ports (home network and Remote View) are exposed. Someone installing it in another home can run it with nothing but Docker.

**Blocked by:** 07 (Remote View on its own read-only port)

**Status:** ready-for-agent

- [ ] One image tag runs on both ARM and x86 machines
- [ ] A Docker Compose example starts cDashboard with a mounted config file and environment-variable secrets
- [ ] Both ports are exposed and work from the container
- [ ] A missing or invalid config fails the container at startup with a clear message in its logs
