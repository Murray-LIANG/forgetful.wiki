# Kubernetes Demo

## Tips

1. Create nasserver, filesystem, nfs share on Unity.
   
   **NOTE: the version of nfs share should be of version NFSv4, and allow access from any host.**

2. The docker daemon on all Nodes in K8S should be configured with DNS.
    ```bash
    sudo vim /etc/docker/daemon.json

    { 
        "dns": ["10.245.177.15"]
    }

    sudo systemctl restart docker.service
    ```

## References

- Container image: quay.io/murray_liang/csi-unity
- Code repo: https://github.com/Murray-LIANG/csi-attack

## Commands:

```bash
kubectl run -it --rm --image=mysql:5.6 --restart=Never mysql-client -- bash

mysql -h 10.244.2.13 -p password

mysql> use mysql

mysql> create table my_id(id int(4));

mysql> insert my_id values(111);

mysql> select * from my_id;

# Shutdown the Node

# Monitor the service is up on another Pod and Node.
```