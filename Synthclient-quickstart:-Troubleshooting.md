# Troubleshooting Guide

Common issues:
- Certificates
- Networking
- Docker?

## Certificates

Cert issues

## Networking

Network and firewall configuration is one of the most common causes for synthclient startup failure. In order to troubleshoot network issues, you should have the following tools ready:

- ping
- dig 
- nc (netcat)
- wget or curl
- netstat

If you're using docker to run synthclient, we provide a docker image `synthclient-tools` which includes all the above tools as well as synthclient. You can call the tool inside a docker container instance using:

```
docker run -i ghcr.io/securedna/synthclient-tools ping
```

replacing `ping` with any of the listed tools as needed.
