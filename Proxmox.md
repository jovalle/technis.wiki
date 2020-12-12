# Proxmox

Incredibly simple virtualization platform. Leverages QEMU/KVM and bundles in support for ZFS, Ceph, and ACME to name a few.

## VMs

### Watchtower

Until migrating everything to a Kubernetes cluster spanning Raspberry Pis and the x86-64 hosts lying around the house, will continue to leverage docker-compose for home entertainment. More about that [here](https://github.com/jovalle/watchtower). 

Moving from baremetal to a VM was a bit tricky but happy to report GPU Passthrough is working! Well it always "worked" but only if enabled as the primary GPU, foregoing Proxmox console capabilities. There are plenty of guides out there suggesting OMVF + q35. Pass. They all seem to advertise `x-vga=on` which means requiring a physical display and likely binding the GPU to a singular VM.

After enabling amd_iommu and other modules on the Proxmox host (follow those other guides up until VM creation 😄), and through some trial and error, we have the following:

```
agent: 1
boot: order=scsi0;net0
cores: 8
cpu: host,hidden=1,flags=+pcid
hostpci0: 09:00
memory: 16384
name: watchtower
net0: virtio=AE:57:23:62:CC:A5,bridge=vmbr0,firewall=1
numa: 0
ostype: l26
scsi0: local-lvm:vm-100-disk-0,size=128G
scsihw: virtio-scsi-pci
smbios1: uuid=05c168cb-eda2-4335-957e-b01e7ecab020
sockets: 1
vmgenid: 49ceaf15-6f55-4273-a69b-17f5f6d22966
```

NVIDIA card is fully visible to the guest VM (and underlying containers) and Proxmox Console capabilities are retained. Best of both worlds.
```
root@watchtower:~# nvidia-smi
Sat Dec 12 13:00:51 2020
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 455.45.01    Driver Version: 455.45.01    CUDA Version: 11.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  GeForce GTX 108...  Off  | 00000000:00:10.0 Off |                  N/A |
|  0%   38C    P5    17W / 250W |      0MiB / 11178MiB |      2%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```


## Web UI

Default port is 8006. Boo. Using NGINX to redirect traffic from port 80 to 443 and then again from 443 to 8006.

The [docs](https://pve.proxmox.com/wiki/Web_Interface_Via_Nginx_Proxy) are slightly outdated. See following code snippet for working config (/etc/nginx/conf.d/proxmox.conf).

```
upstream proxmox {
    server "cerberus.techn.is";
}

server {
    listen 80 default_server;
    rewrite ^(.*) https://$host$1 permanent;
}

server {
    listen 443 ssl;
    server_name _;
    ssl_certificate /etc/pve/local/pveproxy-ssl.pem;
    ssl_certificate_key /etc/pve/local/pveproxy-ssl.key;
    proxy_redirect off;
    location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_pass https://localhost:8006;
        proxy_buffering off;
        client_max_body_size 0;
        proxy_connect_timeout  3600s;
        proxy_read_timeout  3600s;
        proxy_send_timeout  3600s;
        send_timeout  3600s;
    }
}
```

Notice the use of `pveproxy-ssl.{key,pem}`. Using ACME + cloudflare DNS challenge + Let's Encrypt to procure a TLS cert for "cerberus.techn.is".