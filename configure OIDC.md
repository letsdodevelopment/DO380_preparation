# Configure OIDC Authentication and Group Synchronization

Learning Goal: Implement, troubleshoot and manage Keycloak-based OpenID Connect (OIDC) authentication and group synchronization in a OpenShift cluster

## Keycloak installation
Though keycloak is out of scope for DO380, i choose to learn this.

### Business requirement
A organization (org-a) requires a dedicated identity provider for external contractors and partners. You have obtained the supported Red Hat build of Keycloak server distribution.
You are responsible for establishing a working Keycloak instance.

Keycloak will be installed on existing lab and it will be installed as VM. Since it is lab, a 4 GB RAM, 30 GB and 2 vCPU is sufficient.

### Keycloak VM provisioning
To provision a VM with this configuration, refer to virt-install --help or man virt-install. Below is what decided

| Parameter          | Selection                 |
| ------------------ | ------------------------- |
| Operating system   | RHEL 9.8                  |
| Architecture       | x86_64                    |
| Installation media | `rhel-9.8-x86_64-dvd.iso` |
| Java               | Red Hat OpenJDK 25        |
| Keycloak           | 26.6.10                   |
|      Name      |          keycloak          |
| vCPUs              | 2                         |
| RAM                | 4 GiB                     |
| Disk               | 30 GiB QCOW2              |
| Network bridge     | `br0`                     |

```bash

export CDROMLOCATION=/var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso
export VMDISKLOCATION=/var/lib/libvirt/images/keycloak.qcow2
sudo --preserve-env=CDROMLOCATION,VMDISKLOCATION virt-install \
 --name keycloak --memory 4096 --vcpus 2 --cpu host-passthrough \
 --disk path=$VMDISKLOCATION,format=qcow2,size=30,target.bus=virtio \
 --cdrom $CDROMLOCATION \ --network=br0,model=virtio
 --autoconsole none --wait
 

```

#### Decisions

##### Why I choose host-passthrough?
Because I have single host i.e. no live migration requirements, QEMU recommends this mode.

##### Where to store the file?
You need to know the pool name and then the path of this pool
```Bash
[ocpuser1@ocpsrv ~]$ sudo virsh pool-list
 Name     State    Autostart
------------------------------
 images   active   yes

# luckily it is only one pool here
[ocpuser1@ocpsrv ~]$ sudo virsh pool-info images
Name:           images
UUID:           39a0950e-c69c-4a4b-a7c9-3b6abae32735
State:          running
Persistent:     yes
Autostart:      yes
Capacity:       1.86 TiB
Allocation:     436.50 GiB
Available:      1.44 TiB

# get the location
[ocpuser1@ocpsrv ~]$ sudo virsh pool-dumpxml images
<pool type='dir'>
  <name>images</name>
    <path>/var/lib/libvirt/images</path>  # we are interested 
</pool>
```

When you copy a file e.g. `iso` into `/var/lib/libvirt/images` folder you should check the `SELinux` context and very handy command `matchpathcon`

```bash
matchpathcon -V /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso
# /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso has context \
# unconfined_u:object_r:user_tmp_t:s0, should be system_u:object_r:virt_image_t:s0

# you can fix this using 
restorecon -vF /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso 
# Relabeled /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso \
# from unconfined_u:object_r:user_tmp_t:s0 to

matchpathcon -V /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso
# /var/lib/libvirt/images/rhel-9.8-x86_64-dvd.iso verified.

```
Now that storage and cd-rom is attached, next important thing is network. Currently all vms on this host are attached to br0

| Parameter  | Meaning                                                             |
| ---------- | ------------------------------------------------------------------- |
| `bridge=`  | Connects the VM directly to an existing network bridge on the host. |
| `network=` | Connects the VM to a named virtual network defined within libvirt.  |

But to confirm this, check e.g. where is worker02 is connected

```bash
[ocpuser1@ocpsrv ~]$ sudo virsh list
 Id   Name       State
--------------------------
 1    keycloak   running
 2    master01   running
 3    master02   running
 4    master03   running
 5    worker01   running
 6    worker02   running

# then use monitor help
[ocpuser1@ocpsrv ~]$ sudo virsh help monitor
 Domain Monitoring (help keyword 'monitor'):
    domblkerror                    Show errors on block devices
    domblkinfo                     domain block device size information
    domblklist                     list all domain blocks
    domblkstat                     get device block stats for a domain
    domcontrol                     domain control interface state
    domif-getlink                  get link state of a virtual interface
    domifaddr                      Get network interfaces' addresses for a running domain
    domiflist                      list all domain virtual interfaces
    domifstat                      get network interface stats for a domain
    dominfo                        domain information
    dommemstat                     get memory statistics for a domain
    domstate                       domain state
    domstats                       get statistics about one or multiple domains
    domtime                        domain time
    list                           list domains

[ocpuser1@ocpsrv ~]$ sudo virsh domiflist 6
 Interface   Type     Source   Model    MAC
-----------------------------------------------------------
 vnet5       bridge   br0      virtio   52:54:00:10:02:32

```

**XML Validation**

```bash
sudo --preserve-env=CDROMLOCATION,VMDISKLOCATION virt-install --name keycloak \
 --memory 4096 --vcpus 2 --cpu host-passthrough \
 --disk path=$VMDISKLOCATION,format=qcow2,size=30,target.bus=virtio \
 --cdrom $CDROMLOCATION \ --network=br0,model=virtio --dry-run --print-xml
```

| Component          | Generated configuration   | Status |
| ------------------ | ------------------------- | ------ |
| Guest OS detection | RHEL 9.8                  | ✅      |
| CPU                | 2 vCPUs, host-passthrough | ✅      |
| Memory             | 4194304 KiB = 4 GiB       | ✅      |
| OS disk            | QCOW2, VirtIO, `vda`      | ✅      |
| DVD drive          | SATA, read-only           | ✅      |
| Network            | `br0`, VirtIO             | ✅      |
| Graphical display  | VNC                       | ✅      |

`virt-install` generates two configurations for the same VM during a multiphase installation.
| Configuration | First XML       | Second XML       |
| ------------- | --------------- | ---------------- |
| Purpose       | OS installation | Normal operation |
| Boot order    | CD-ROM → HDD    | HDD              |
| ISO attached  | Yes             | No               |

Since we intend to use Cockpit for the RHEL installation, we can prevent `virt-install` from automatically launching its own console viewer using a flag `--noautoconsole` but the use of this flag immediately shutsdown the VM. Here shutdown = `destroy` Hence we must use flag `--wait`

