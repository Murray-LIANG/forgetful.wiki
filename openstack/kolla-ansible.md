# Customize kolla for Dell

The official repo was forked to https://github.com/Murray-LIANG/kolla.

The branch is `dell-customize`.


# Start local docker registry

## Set up the registry
Use the script: `https://github.com/Murray-LIANG/kolla/blob/master/tools/start-registry`

Or the command line:
**NOTE: Use port 5050 on host to avoid conflict with the port used by keystone.**
``` bash
docker run -d \
    --name registry \
    --restart=always \
    -p 5050:5000 \
    -v registry:/var/lib/registry \
    registry:2
```

## Set up the GUI to view the images in local registry
``` bash
docker run -d -p 8080:80 \
    --restart=always \
    -e ENV_DOCKER_REGISTRY_HOST=192.168.1.3 \
    -e ENV_DOCKER_REGISTRY_PORT=5050 \
konradkleine/docker-registry-frontend:v2
```
