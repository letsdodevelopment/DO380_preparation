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
# provision keycloak VM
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

### matchpathcon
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

But to confirm this, check e.g. where is worker02 is connected.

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
sudo --preserve-env=CDROMLOCATION,VMDISKLOCATION virt-install \
 --name keycloak \--memory 4096 --vcpus 2 --cpu host-passthrough \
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

## Configuring RHEL OS
While installing OS select these two things
- server
- Guest agents

register RHEL with redhat using `sudo subscription-manager register`

```bash
sudo dnf install java-25-openjdk-headless.x86_64
# check version
java --version
openjdk 25.0.5.1 2026-11-17 LTS
OpenJDK Runtime Environment (Red_Hat-25.0.5.1.2-1) (build 25.0.5.1+2-LTS)
OpenJDK 64-Bit Server VM (Red_Hat-25.0.5.1.2-1) (build 25.0.5.1+2-LTS, mixed mode, sharing)

ls -l $(which java)
lrwxrwxrwx. 1 root root 22 Dec 26 10:31 /usr/bin/java -> /etc/alternatives/java

ll /etc/alternatives/java
lrwxrwxrwx. 1 root root 37 Dec 26 10:31 /etc/alternatives/java -> /usr/lib/jvm/java-25-openjdk/bin/java

# who own this file
rpm -qf /usr/lib/jvm/java-25-openjdk/bin/java
java-25-openjdk-headless-25.0.5.1.2-1.1.el9.x86_64

```

Understand java and its path

| Path                                    | Purpose                       |
| --------------------------------------- | ----------------------------- |
| `/usr/bin/java`                         | Command entry point           |
| `/etc/alternatives/java`                | System-wide Java selection    |
| `/usr/lib/jvm/java-25-openjdk/bin/java` | Selected Java executable path |

Side Topic - How to change default java

```shell
[kcadmin@keycloak ~]$ alternatives --display java
# java - status is auto.
# link currently points to /usr/lib/jvm/java-25-openjdk/bin/java
# /usr/lib/jvm/java-25-openjdk/bin/java - family java-25-openjdk priority 1
# follower alt-java: /usr/lib/jvm/java-25-openjdk/bin/alt-java
# follower jcmd: /usr/lib/jvm/java-25-openjdk/bin/jcmd
# follower keytool: /usr/lib/jvm/java-25-openjdk/bin/keytool
# follower rmiregistry: /usr/lib/jvm/java-25-openjdk/bin/rmiregistry
# follower jre: /usr/lib/jvm/java-25-openjdk
# follower alt-java.1.gz: /usr/share/man/man1/alt-java-java-25-openjdk.1.gz
# follower java.1.gz: /usr/share/man/man1/java-java-25-openjdk.1.gz
# follower jcmd.1.gz: /usr/share/man/man1/jcmd-java-25-openjdk.1.gz
# follower keytool.1.gz: /usr/share/man/man1/keytool-java-25-openjdk.1.gz
# follower rmiregistry.1.gz: /usr/share/man/man1/rmiregistry-java-25-openjdk.1.gz
# Current `best' version is /usr/lib/jvm/java-25-openjdk/bin/java.
``` 

| Command                           | Purpose                                  |
| --------------------------------- | ---------------------------------------- |
| `alternatives --display java`     | Inspect current configuration            |
| `sudo alternatives --config java` | Interactively select the default version |
| `sudo alternatives --auto java`   | Restore automatic selection              |
| `java --version`                  | Validate the active version              |

## Install Keycloak
Before installing keycloak let's check what is in the zip file.

```bash
# extract keycloak
unzip -vl rhbk-26.6.10.zip | head
Archive:  rhbk-26.6.10.zip
 Length   Method    Size  Cmpr    Date    Time   CRC-32   Name
--------  ------  ------- ---- ---------- ----- --------  ----
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/conf/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/themes/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/bin/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/bin/client/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/bin/client/lib/
       0  Stored        0   0% 12-07-2026 21:57 00000000  rhbk-26.6.10/providers/                               |

```

| Option | Purpose                                                       |
| ------ | ------------------------------------------------------------- |
| `-l`   | List archive contents                                         |
| `-v`   | Display additional information, including compression and CRC |
### Installation Directory
The directory will be `/opt` because this is where add-on packages gets normally installed and keycloak will run under `kcsvc` service account. So the user with nologin profile has to be created

```bash
useradd -r -s $(which nologin) kcsvc
# r - creates system account without home directory by default
# s - shell
sudo unzip -d rhbk-26.6.10.zip /opt/
```

| Component          | Purpose                                                               |
| ------------------ | --------------------------------------------------------------------- |
| `-r`               | Creates a system account without creating a home directory by default |
| `-s`               | Specifies the login shell                                             |
| `$(which nologin)` | Dynamically resolves the `nologin` executable path                    |
| `kcsvc`            | Dedicated Keycloak service account                                    |

#### Verification

```bash
[kcadmin@keycloak ~]$ sudo id kcsvc
uid=991(kcsvc) gid=991(kcsvc) groups=991(kcsvc)
```

| Requirement                | Evidence             | Result |
| -------------------------- | -------------------- | ------ |
| Account exists             | `kcsvc`              | ✅      |
| System account             | UID `991`, GID `991` | ✅      |
| Interactive login disabled | `/usr/sbin/nologin`  | ✅      |
| No physical home directory | `/home/kcsvc` absent | ✅      |

Check `kcsvc` account has execute permissions on kc.sh.
```bash
sudo -u kcsvc ls -l /opt/rhbk-26.6.10/bin/kc.sh
-rwxr-xr-x. 1 root root 6956 Dec  7 21:32 /opt/rhbk-26.6.10/bin/kc.sh # others have exec permission

sudo --user=kcsvc /opt/rhbk-26.6.10/bin/kc.sh --version
Keycloak 26.6.10.redhat-00001
JVM: 25.0.5.1 (Red Hat, Inc. OpenJDK 64-Bit Server VM 25.0.5.1+2-LTS)
OS: Linux 5.14.0-741.38.1.el9_9.x86_64 amd64
```

| Component              | Verified result        |
| ---------------------- | ---------------------- |
| Keycloak version       | `26.6.10.redhat-00001` |
| Java runtime           | `25.0.5.1 LTS`         |
| Java vendor            | Red Hat                |
| Service account        | `kcsvc`                |
| Direct execution       | Successful             |
| Installation ownership | `root:root`            |
#### Directory Permissions
The directory where all information is stored is under `/opt/rhbk-26.6.10/data` and this is the directory should be owned by `kcsvc`
Data - directory for the server to store runtime information, such as transaction logs

```Bash
# shell
sudo mkdir -pv /opt/rhbk-26.6.10/data/logs
# mkdir: created directory '/opt/rhbk-26.6.10/data'
# mkdir: created directory '/opt/rhbk-26.6.10/data/logs'

[kcadmin@keycloak ~]$ sudo chown -vR  kcsvc: /opt/rhbk-26.6.10/data/
# changed ownership of 'opt/rhbk-26.6.10/data/logs' from root:root to kcsvc:kcsvc
# changed ownership of 'opt/rhbk-26.6.10/data/' from root:root to kcsvc:kcsvc

[kcadmin@keycloak ~]$ sudo chmod -v 0700 opt/rhbk-26.6.10/data/
# mode of 'opt/rhbk-26.6.10/data/' changed from 0755 (rwxr-xr-x) to 0700 (rwx------)

[kcadmin@keycloak ~]$ sudo chmod -v 0700 opt/rhbk-26.6.10/data/logs
# mode of 'opt/rhbk-26.6.10/data/logs' changed from 0755 (rwxr-xr-x) to 0700 (rwx------)

# verify
export KEYCLOAKIS=/opt/rhbk-26.6.10
sudo ls -ld $KEYCLOCKIS/data $KEYCLOCKIS/data/logs
# drwx------. 6 kcsvc kcsvc 63 Dec 27 09:36 /opt/rhbk-26.6.10/data
# drwx------. 2 kcsvc kcsvc  6 Dec 26 13:51 /opt/rhbk-26.6.10/data/logs

# test on logs directory
sudo --user=kcsvc test -x $KEYCLOCKIS/data/logs && echo $?
# 0
sudo --user=kcsvc test -w $KEYCLOCKIS/data/logs && echo $?
# 0
# test on data directory
sudo --user=kcsvc test -x $KEYCLOCKIS/data/ && echo $?
# 0
sudo --user=kcsvc test -w $KEYCLOCKIS/data/ && echo $?
# 0

```
 
### keycloak startup modes
It has two start up modes
- start-dev
- start

start-dev is clearly focused for testing and development has more losely focused secure runtime. Hence we will use `start` as a starting mode.

| Behaviour                  | `start-dev`             | `start`                |
| -------------------------- | ----------------------- | ---------------------- |
| HTTP                       | Enabled                 | Disabled               |
| Strict hostname resolution | Disabled                | Enabled by default     |
| HTTPS configuration        | Optional                | Expected by default    |
| Intended usage             | Development and testing | Production deployments |
## Configuring Keycloak

For this we need certificates. How to create `CSR` and sign `CSR` is described in [LAB-CA](LAB-CA.md)
We will just verify the certificates

```bash
openssl verify -verify_hostname keycloak.home.arpa \
 -purpose sslserver \
 -CAfile /tmp/lab-ca.crt /opt/rhbk-26.6.10/conf/keycloak.crt
```

### Permissions on certificate files

Certificate files will be copied in `$KEYCLOCKIS/config` directory and permissions will be describe below

|Identity|Required access|
|---|---|
|System administrator|Read and write|
|Keycloak service account|Read only|
|Others|No access|

Because we want system administrators to able to manage the certificate and private key file

```shell

# move
sudo mv -v keycloak.key /opt/rhbk-26.6.10/conf/
sudo mv -v keycloak.crt /opt/rhbk-26.6.10/conf/

# change ownership
sudo chown -v kcadmin:kcsvc /opt/rhbk-26.6.10/conf/keycloak.key 
sudo chown -v kcadmin:kcsvc /opt/rhbk-26.6.10/conf/keycloak.crt
sudo chmod -v 0640 /opt/rhbk-26.6.10/conf/keycloak.key 
sudo chmod -v 0640 /opt/rhbk-26.6.10/conf/keycloak.crt

```

Now that we have provided permissions and place them in right directory, now update `keycloak.conf` file in `/opt/rhbk-26.6.10/conf/` directory with `hostname` and certificate path and file should look as below

```shell
grep ^[^#] $KEYCLOCKIS/conf/keycloak.conf

# https-certificate-file=/opt/rhbk-26.6.10/conf/keycloak.crt
# https-certificate-key-file=/opt/rhbk-26.6.10/conf/keycloak.key
# hostname=keycloak.home.arpa
```


> [!NOTE]
> Keycloak dynamically determines the scheme and port from incoming requests. With our direct HTTPS configuration, the expected address is `https://keycloak.home.arpa:8443`
> 

### Create initial admin user
For clarification, I have `kcadmin` as Linux user and `kcsvc` a system account for running Keycloak service and now we need Keycloak user which will be admin account. It will be `kcadm` and document refers to GUI method but here i will use `cmd` method. 

🔅 Remember these distinctions

|Component|Purpose|
|---|---|
|`kcadmin`|Linux administrator|
|`kcsvc`|Linux service account|
|`kcadm`|Temporary Keycloak administrator|
|`kc.sh`|Keycloak server management|
|`kcadm.sh`|Keycloak administrative CLI|

As per the document, we need to define two environment variables.

```shell
read -srp "enter BOOTSTRAP_PASSWORD: "
# enter password and this is captured in $REPLY
export KC_BOOTSTRAP_ADMIN_USERNAME=kcadm
export KC_BOOTSTRAP_ADMIN_PASSWORD=$REPLY

```

Since we will install and configure Keycloak using `kcsvc`, we will need to use `sudo` and plus these environmental variables. But before we start we will need to build this application. And this must happen using `sudo` i.e. root

```shell
sudo /opt/rhbk-26.6.10/bin/kc.sh build --db=dev-file
```

Since this is lab, no database is used. Instead dev-file is used for lab purpose only.

| Phase             | Execution account | Purpose                                             |
| ----------------- | ----------------- | --------------------------------------------------- |
| build             | `root` via `sudo` | Modify and optimize application artifacts           |
| start --optimized | `kcsvc`           | Start Keycloak using the previously built artifacts |


> [!NOTE] 
>  🌀 The `--optimized` flag instructs Keycloak to skip the automatic build during startup. And another important distinction: The build requires appropriate write permissions. We are using `root` because of our existing installation ownership.

#### Verify and start
When everything runs as expected check the current config.

```shell
[kcadmin@keycloak ~]$ kc.sh show-config 
Current Mode: production
Current Configuration:
	kc.hostname =  keycloak.home.arpa (keycloak.conf)
	kc.log-console-output =  default (classpath application.properties)
	kc.db =  dev-file (Persisted)
	kc.optimized =  true (Persisted)
	kc.version =  26.6.10.redhat-00001 (SysPropConfigSource)
	kc.https-certificate-file =  /opt/rhbk-26.6.10/conf/keycloak.crt (keycloak.conf)
	kc.https-certificate-key-file =  /opt/rhbk-26.6.10/conf/keycloak.key (keycloak.conf)
	kc.log-file =  /opt/rhbk-26.6.10/bin/../data/log/keycloak.log (classpath application.properties)
```

Now start the Keycloak service

```shell

sudo --user=kcsvc \
 --preserve-env=KC_BOOTSTRAP_ADMIN_USERNAME,KC_BOOTSTRAP_ADMIN_PASSWORD \
 $KEYCLOAKIS/bin/kc.sh start --optimized

```

#### HTTPS and OIDC Verification
An OIDC provider publishes a JSON document describing its authentication endpoints and configuration and it exposes this document as below

```shell
/realms/{realm-name}/.well-known/openid-configuration

curl -s https://keycloak.home.arpa:8443/realms/master/.well-known/openid-configuration | jq -r .issuer

# https://keycloak.home.arpa:8443/realms/master

```

The issuer uniquely identifies this OIDC provider's realm. Its value must match the `iss` claim in ID tokens issued by that realm.

### Keycloak realm configuration
A Keycloak realm manages its own users, credentials, groups, roles and clients. Realms provide isolation between these resources. You can read this as Multi-tenancy.

Red Hat recommends reserving the `master` realm for administering Keycloak and managing other realms.

Here are few examples of about Realm

#### Model 1 — Realm per tenant

```mermaid
flowchart TD
    K[Keycloak Server]
    K --> A[Company A Realm]
    K --> B[Company B Realm]
    A --> AU[Users and Groups]
    A --> AC[Clients]
    B --> BU[Users and Groups]
    B --> BC[Clients]

```

Each company has its own isolated realm, users, groups, clients and authentication configuration. So here Company A and Company B are two different tenants.

#### Model 2 — Organizations within a shared realm

```mermaid
flowchart TD
    K[Keycloak Server]
    K --> R[Shared Realm]
    R --> C[Shared Clients]
    R --> A[Organization A]
    R --> B[Organization B]
    A --> AG[Organization Groups]
    B --> BG[Organization Groups]
```

Keycloak Organizations enable multi-tenancy within a realm, particularly for business-to-business scenarios. [Red Hat Documentation](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/26.6/html/server_administration_guide/managing_organizations?utm_source=chatgpt.com). This is more like a Organization Units of Active Directory.

#### Architecture of this Lab

Here we are using external_providers as the name of our realm.

```mermaid
flowchart TD
    K[Keycloak Server]
    K --> M[master]
    K --> E[external_providers]
    E --> C[Client: openshift]
    E --> G[Realm Groups]
    G --> CO[contractors]
    G --> PA[partners]
    CO --> A[andreas]
    CO --> B[carsten]
    PA --> J[joachin]

```

In this case, the issuer would be as below

```shell
https://keycloak.home.arpa:8443/realms/external_providers
```

#### Authenticate and get token

I have to establish an authenticated administrative session using `kcadm.sh`, without exposing the password on the command line. When you type kcadm.sh without any flag here is the first line

```shell
Use 'kcadm.sh config credentials' command with username and password to start a session against a specific
server and realm.

```

But this won't work out of the box as you will get the following error message

```shell
/opt/rhbk-26.6.10/bin/kcadm.sh config credentials --server https://keycloak.home.arpa:8443 \
--realm master --user kcadm
# Logging into https://keycloak.home.arpa:8443 as user kcadm of realm master
# Enter password:
# Failed to send request - (certificate_unknown) PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target

```

Here clearly a certificate error. Even though `kcadm.sh` runs on the same VM as Keycloak, it is an independent Java-based HTTPS client.

##### Keytool and Java certificate trust

This is side topic but must. As a first step check what `keytool` knows.

```shell
[kcadmin@keycloak ~]$ keytool --list
keytool error: java.lang.Exception: Keystore file does not exist: /home/kcadmin/.keystore

```

As seen above, by default `keytool` checks if there are any `keystore` file in local directory. Now what is in the default keystore. Password is blank

```shell
[kcadmin@keycloak ~]$ keytool --list -cacerts
Enter keystore password:  

*****************  WARNING WARNING WARNING  *****************
* The integrity of the information stored in your keystore  *
* has NOT been verified!  In order to verify its integrity, *
* you must provide your keystore password.                  *
*****************  WARNING WARNING WARNING  *****************

Keystore type: JKS
Keystore provider: SUN

Your keystore contains 118 entries
```

There are 118 entries, but for us it is important if my lab-ca.crt is already there. To know this I need to create SHA256 fingerprint because all certs in default store has SHA256 fingerprint

```shell
openssl x509 -in /tmp/lab-ca.crt -noout -fingerprint
# SHA1 Fingerprint=7A:25:87:10:4D:A2:64:C6:1D:B5:55:35:B7:3A:66:5B:81:2C:B6:62

openssl x509 -in /tmp/lab-ca.crt \
-noout -SHA256 -fingerprint SHA256 
# Fingerprint=55:30:49:50:74:C8:AA:C4:82:54:5D:CD:71:03:59:F3:E4:24:C7:A8:6E:FC:EA:EC:02:C1:AB:E5:3A:E1:30:62

```

I compare `lab-ca.crt` `SHA256` fingerprint with `keytool --list -cacerts`  and it was not found. 


> [!Tip]
> By the `-SHA256` flag is hidden under  `-* Any supported digest, used for signing and printing` when you type `keytool --help` 


This means, we have two options, update the default store or create dedicated one

| Approach                    | Scope                                                           |
| --------------------------- | --------------------------------------------------------------- |
| RHEL system-wide truststore | Applications using the shared system truststore, including Java |
| Dedicated Java truststore   | Applications explicitly configured to use that truststore       |

I choose a **dedicated truststore** for this exercise so that we can establish trust specifically for the Keycloak Admin CLI without modifying system-wide trust.

You need to review keytool documentation for this

```shell
# import ca certificate
keytool -import -f /tmp/lab-ca.crt -storetype JKS \
 -keystore truststore.jks -storepass -alias lab-ca

# verify

```

if the `-keystore ks_file` option is specified but `ks_file` doesn't exist, then it is created. In my case it is truststore.jks

```shell
keytool -list -keystore truststore.jks 
Enter keystore password:  
Keystore type: JKS
Keystore provider: SUN

Your keystore contains 1 entry

lab-ca, Dec 27, 2026, trustedCertEntry, 
# Certificate fingerprint (SHA-256): \
# 55:30:49:50:74:C8:AA:C4:82:54:5D:CD:\
# 71:03:59:F3:E4:24:C7:A8:6E:FC:EA:EC:02:C1:AB:E5:3A:E1:30:62
```

| Validation          | Result               |
| ------------------- | -------------------- |
| Keystore type       | JKS ✅                |
| Number of entries   | 1 ✅                  |
| Alias               | `lab-ca` ✅           |
| Entry type          | `trustedCertEntry` ✅ |
| SHA-256 fingerprint | Exact match ✅        |

#####  Change keystore password 
Here is a side learning, on how to change storepass

```shell
[kcadmin@keycloak ~]$ keytool -storepasswd -keystore truststore.jks 
Enter keystore password:  
New keystore password: 
Re-enter new keystore password:
```

Now lets try authentication again.

```shell
# small preparation
export PATH=$PATH:$KEYCLOAKIS/bin
read -sr TRUSTPASS
read -sr KCADMPWD
KEYCLOAKSRV=https://keycloak.home.arpa:8443
REALM=master
KEYCLOAKUSER=kcadm

# authenticate and generate token
kcadm.sh config credentials --server $KEYCLOAKSRV --user $KEYCLOAKUSER \
 --password $KCADMPWD --realm $REALM --truststore truststore.jks --trustpass $TRUSTPASS

```

Validate access

```shell
kcadm.sh get realms --truststore truststore.jks \
 --trustpass $TRUSTPASS \
 --fields id,realm,enabled,displayName
```

```json
[
  {
    "id": "f5aa8ef5-838d-457c-accd-43dde68ffc87",
    "realm": "master",
    "displayName": "Red Hat build of Keycloak",
    "enabled": true
  }
]
```

| Validation                   | Result       |
| ---------------------------- | ------------ |
| TLS certificate trust        | ✅ Successful |
| Keycloak authentication      | ✅ Successful |
| Authenticated session reuse  | ✅ Successful |
| Authorization to list realms | ✅ Successful |
| Master realm enabled         | ✅ Confirmed  |

#### Create realm/Tenant - external_providers realm
I need to create tenant for external contractors and partners

| Requirement              | Value                           |
| ------------------------ | ------------------------------- |
| Realm name               | `external_providers`            |
| Enabled                  | `true`                          |
| Authentication mechanism | Existing administrative session |
| Configuration method     | Keycloak Admin CLI              |

```
kcadm.sh create realms --set realm=external_providers --set enabled=true
```


```shell
kcadm.sh create realms --set realm=external_providers \
 --set enabled=true --truststore truststore.jks
```

Verify if the tenant is created

```shell
[kcadmin@keycloak ]$ kcadm.sh get realms --truststore truststore.jks --trustpass $TRUSTPASS --fields id,realm,enabled,displayName
[ {
  "id" : "a4e1186b-cdb2-453d-9cb1-af6e883baf5a",
  "realm" : "external_providers",
  "enabled" : true
}, {
  "id" : "f5aa8ef5-838d-457c-accd-43dde68ffc87",
  "realm" : "master",
  "displayName" : "Red Hat build of Keycloak",
  "enabled" : true
} ]

```

|Group|Future OpenShift role|Project|
|---|---|---|
|`contractors`|edit|`auth-oidc`|
|`partners`|view|`auth-oidc`|

#### Creating Keycloak groups

Here group is endpoint but there are other endpoint e.g. user, clients etc

```shell
# create contractor group
kcadm.sh create groups --target-realm=external_providers \
 --set name=contractors \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS
 
# create partners group
kcadm.sh create groups --target-realm=external_providers \
 --set name=partners \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS
```

##### Verifying groups

```shell
kcadm.sh get groups --target-realm external_providers --truststore truststore.jks --trustpass $TRUSTPASS | jq
```

```json
[
  {
    "id": "133ca980-4ef9-45d7-bd6b-8a81f636aab2",
    "name": "contractors",
    "path": "/contractors",
    "subGroupCount": 0,
    "subGroups": [],
    "access": {
      "view": true,
      "viewMembers": true,
      "manageMembers": true,
      "manage": true,
      "manageMembership": true
    }
  },
  {
    "id": "7917e659-04d9-401e-8f0b-edc2a51a3dc0",
    "name": "partners",
    "path": "/partners",
    "subGroupCount": 0,
    "subGroups": [],
    "access": {
      "view": true,
      "viewMembers": true,
      "manageMembers": true,
      "manage": true,
      "manageMembership": true
    }
  }
]

```


Both are top-level groups with unique IDs. Remember the distinction between `name` and `path` when we configure OIDC claims later.

|Group|Path|Status|
|---|---|---|
|`contractors`|`/contractors`|✅ Created|
|`partners`|`/partners`|✅ Created|

#### Creating users

As groups are created we will create users, command is more or less similar

```shell
kcadm.sh create users --target-realm external_providers --set \
 username=andreas -s enabled=true \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS
# Created new user with id '4fb08588-f6e8-43d3-8329-b3e0f49d4aa1'

kcadm.sh create users --target-realm external_providers --set \
 username=carsten -s enabled=true \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS
# Created new user with id '987cd61b-5508-4dda-877f-bae888fee65b'

kcadm.sh create users --target-realm external_providers --set \
 username=joachin -s enabled=true \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS
# Created new user with id 'a5c621de-0f11-4b08-9e87-4566198727c6'
```

##### Verify users

```shell
[kcadmin@keycloak ]$ kcadm.sh get users --target-realm external_providers  --truststore truststore.jks  --trustpass $TRUSTPASS --fields id,username,enabled | jq
[
  {
    "id": "4fb08588-f6e8-43d3-8329-b3e0f49d4aa1",
    "username": "andreas",
    "enabled": true
  },
  {
    "id": "987cd61b-5508-4dda-877f-bae888fee65b",
    "username": "carsten",
    "enabled": true
  },
  {
    "id": "a5c621de-0f11-4b08-9e87-4566198727c6",
    "username": "joachin",
    "enabled": true
  }
]

```

#### Configuring user credentials
Currently, users are created and enabled their accounts without assigning passwords, now lets do set a temporary password

```shell
read -sr TMPPWD
kcadm.sh set-password --target-realm external_providers \
 --truststore truststore.jks --trustpass $TRUSTPASS  \
 --username sophia \
 --new-password "$TMPPWD" -t

```

##### verify the change

```shell
[kcadmin@keycloak ]$ kcadm.sh get users/7c931743-74f9-43e6-bdf8-e40e1909bdf3 --target-realm external_providers  --truststore truststore.jks  --trustpass $TRUSTPASS | jq
{
  "id": "7c931743-74f9-43e6-bdf8-e40e1909bdf3",
  "username": "sophia",
  "emailVerified": false,
  "enabled": true,
  "createdTimestamp": 1798729830392,
  "totp": false,
  "disableableCredentialTypes": [],
  "requiredActions": [
    "UPDATE_PASSWORD" # This is important
  ],
  "notBefore": 0,
  "access": {
    "manageGroupMembership": true,
    "resetPassword": true,
    "view": true,
    "mapRoles": true,
    "impersonate": true,
    "manage": true
  }
}

```

#### Assigning users to groups
Below is the mapping for the user to the group

| Username | `userId`                               | Group       | `groupId`                              |
| -------- | -------------------------------------- | ----------- | -------------------------------------- |
| andreas  | `4fb08588-f6e8-43d3-8329-b3e0f49d4aa1` | contractors | `133ca980-4ef9-45d7-bd6b-8a81f636aab2` |
| carsten  | `987cd61b-5508-4dda-877f-bae888fee65b` | contractors | `133ca980-4ef9-45d7-bd6b-8a81f636aab2` |
| joachin  | `a5c621de-0f11-4b08-9e87-4566198727c6` | partners    | `7917e659-04d9-401e-8f0b-edc2a51a3dc0` |
| sophia   | `7c931743-74f9-43e6-bdf8-e40e1909bdf3` | partner     | `7917e659-04d9-401e-8f0b-edc2a51a3dc0` |

Adding user to group is bit involved

```shell
kcadm.sh update users/<userId>/groups/<groupId> -r demorealm -s realm=demorealm -s userId=userId -s groupId=groupId -n
```

What is the purpose of `--no-merge`

| Short | Long             | Purpose                                                      |
| ----- | ---------------- | ------------------------------------------------------------ |
| `-r`  | `--target-realm` | Selects the realm against which the operation executes.      |
| `-s`  | `--set`          | Sets attributes in the JSON request body.                    |
| `-n`  | `--no-merge`     | performs PUT directly without check i.e. doing get operation |


```shell

PARTNERID="7917e659-04d9-401e-8f0b-edc2a51a3dc0"
CONTRACTID="133ca980-4ef9-45d7-bd6b-8a81f636aab2"
andreasid="4fb08588-f6e8-43d3-8329-b3e0f49d4aa1"
carstenid="a5c621de-0f11-4b08-9e87-4566198727c6"
joachinid="a5c621de-0f11-4b08-9e87-4566198727c6"
sophiaid="7c931743-74f9-43e6-bdf8-e40e1909bdf3"

kcadm.sh update users/$sophiaid/groups/$PARTNERID \
 --target-realm external_providers \
 --set userId=$sophiaid \
 --set groupId=$PARTNERID \
 --no-merge  --truststore truststore.jks \
 --trustpass $TRUSTPASS
```

#####  Verify
You need to know the API call to get the membership of a group. Here is the below

```
#### GET /admin/realms/{realm}/groups/{group-id}/members

```

Lets use above and convert it to apply for `kcadm.s`h to find members of partner group

```shell
kcadm.sh get groups/$PARTNERID/members  --target-realm external_providers  --truststore truststore.jks  --trustpass $TRUSTPASS | jq
[
  {
    "id": "a5c621de-0f11-4b08-9e87-4566198727c6",
    "username": "joachin",
    "emailVerified": false,
    "enabled": true,
    "createdTimestamp": 1798387673679,
    "totp": false,
    "disableableCredentialTypes": [],
    "requiredActions": [
      "UPDATE_PASSWORD"
    ],
    "notBefore": 0
  },
  {
    "id": "7c931743-74f9-43e6-bdf8-e40e1909bdf3",
    "username": "sophia",
    "emailVerified": false,
    "enabled": true,
    "createdTimestamp": 1798729830392,
    "totp": false,
    "disableableCredentialTypes": [],
    "requiredActions": [
      "UPDATE_PASSWORD"
    ],
    "notBefore": 0
  }
]

```

```shell
# contractors
kcadm.sh get groups/$CONTRACTID/members  --target-realm external_providers  --truststore truststore.jks  --trustpass $TRUSTPASS | jq

[
  {

    "id": "4fb08588-f6e8-43d3-8329-b3e0f49d4aa1",
    "username": "andreas",
    "emailVerified": false,
    "enabled": true,
    "createdTimestamp": 1798387638572,
    "totp": false,
    "disableableCredentialTypes": [],
    "requiredActions": [
      "UPDATE_PASSWORD"
    ],
    "notBefore": 0
  },
  {
    "id": "987cd61b-5508-4dda-877f-bae888fee65b",
    "username": "carsten",
    "emailVerified": false,
    "enabled": true,
    "createdTimestamp": 1798387656977,
    "totp": false,
    "disableableCredentialTypes": [],
    "requiredActions": [
      "UPDATE_PASSWORD"
    ],
    "notBefore": 0
  }
]
```

## Keycloak OIDC client configuration

This is new topic and complicated and hence it has its own section. We must establish the relationship between OpenShift and Keycloak. Hence we need to understand who is client and who is server here

|Component|OIDC role|
|---|---|
|OpenShift|OIDC Client (Relying Party)|
|Keycloak — `external_providers` realm|OpenID Provider (OP)|

### OIDC Authorization Code Flow
There is one important step in the **OIDC Authorization Code Flow**, which OpenShift uses. [Red Hat Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/authentication_and_authorization/configuring-identity-providers?utm_source=chatgpt.com)

1. Andreas connects to the OpenShift Portal, OCP determines Andreas is not logged in.
2. OCP redirects browser to Keycloak.
	1. Andreas enters his credentials on Keycloak.
	2. Keycloak successfully authenticates Andreas.
3. Keycloak redirects Andreas's browser back to OpenShift with a temporary **authorization code**.
4. The OpenShift OAuth server exchanges this code directly with Keycloak.
5. Keycloak returns an **ID token** and an **access token**. [openid.net](https://openid.net/specs/openid-connect-core-1_0.html?utm_source=chatgpt.com)

This exchange allows Andreas's password to remain exclusively with Keycloak.

We now have two tokens.

- ID token
- Access token

|Token|Purpose|
|---|---|
|ID token|Establishes who authenticated.|
|Access token|Authorizes access to protected resources, such as Keycloak's UserInfo endpoint.|

**An important distinction in our architecture**
- **Keycloak** authenticates Andreas and issues its tokens.
- **OpenShift's OAuth server** validates the identity and issues its own access token for accessing the OpenShift API.
- **OpenShift RBAC** determines whether Andreas can perform operations within `auth-oidc`. [Red Hat Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/authentication_and_authorization/configuring-internal-oauth?utm_source=chatgpt.com)

Imagine Keycloak authenticates users for both OpenShift and another application, such as Grafana. Andreas presents a valid, unexpired ID token issued specifically for Grafana.

**How would OpenShift determine whether that ID token was intended for OpenShift?**
Hint — revisit the `claims_supported` section of your earlier OIDC discovery document.

```json
[ocpuser1@ocpsrv ~]$ curl -s https://keycloak.home.arpa:8443/realms/external_providers/.well-known/openid-configuration | jq .claims_supported
[
  "iss",
  "sub", # subject
  "aud", # audience
  "exp",
  "iat",
  "auth_time",
  "name",
  "given_name",
  "family_name",
  "preferred_username",
  "email",
  "acr",
  "azp",
  "nonce"
]
```

|Token audience|Audience validation|
|---|---|
|`"aud": "openshift"`|✅ Pass|
|`"aud": "grafana"`|❌ Fail|

#### What is available in the existing realm

```shell
kcadm.sh get clients --target-realm external_providers \
 --truststore truststore.jks \
 --fields id,clientId,protocol,publicClient,enabled
Enter truststore password:

[ {
  "id" : "69ada1ac-9599-4c2f-b9b2-84771131eff7",
  "clientId" : "account",
  "enabled" : true,
  "publicClient" : true,
  "protocol" : "openid-connect"
}, {
  "id" : "f53b8ac4-516e-487a-924b-c444898ff52b",
  "clientId" : "account-console",
  "enabled" : true,
  "publicClient" : true,
  "protocol" : "openid-connect"
}, {
  "id" : "7486e1c0-cb9f-4036-9b51-ced0279a8917",
  "clientId" : "admin-cli",
  "enabled" : true,
  "publicClient" : true,
  "protocol" : "openid-connect"
}, {
  "id" : "7e022dbe-8707-4a25-9450-d28b7008df2f",
  "clientId" : "broker",
  "enabled" : true,
  "publicClient" : false,
  "protocol" : "openid-connect"
}, {
  "id" : "4e00d9d4-c9df-45b4-ba03-1fa7b614a74e",
  "clientId" : "realm-management",
  "enabled" : true,
  "publicClient" : false,
  "protocol" : "openid-connect"
}, {
  "id" : "413c7401-3851-4ed4-aa23-10034255eec9",
  "clientId" : "security-admin-console",
  "enabled" : true,
  "publicClient" : true,
  "protocol" : "openid-connect"
} ]
```

To create a client configuration for OpenShift lets agree on these parameters

```json
{
  "id" : "413c7401-3851-4ed4-aa23-10034255eec9", # automatically generated
  "clientId" : "security-admin-console", # it will be openshift in our case
  "enabled" : true, # will be enabled
  "publicClient" : true, # will be false since our client will be confidential
  "protocol" : "openid-connect" # will use
}

```

| Client type         | Characteristic                                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Public client       | Cannot securely maintain the confidentiality of its credentials.                                                                                  |
| Confidential client | Can securely store credentials and authenticate itself to Keycloak and  provide client secrets when they exchange the temporary codes for tokens. |

### Discovering the redirect URI

You need to know what is the route configured for `openshift-authentication` and then name which you have decided by esp `oauth.spec.identityProviders.name` and one thing to remember `oauth2callback`


```
https://oauth-openshift.apps.ocp.home.arpa/oauth2callback/org-a
```

| Parameter                       | Example                              | Who determines it?                                  |
| ------------------------------- | ------------------------------------ | --------------------------------------------------- |
| `clientID`                      | `openshift`                          | You choose it during Keycloak client registration.  |
| `spec.identityProviders[].name` | `org-a`                              | You choose it during OpenShift OAuth configuration. |
| OAuth hostname                  | `oauth-openshift.apps.ocp.home.arpa` | OpenShift cluster configuration                     |
| `/oauth2callback/`              | Fixed path                           | OpenShift implementation                            |

```shell
[ocpuser1@ocpsrv ~]$ oc explain oauth.spec.identityProviders.openID.clientID
GROUP:      config.openshift.io
KIND:       OAuth
VERSION:    v1

FIELD: clientID <string>


DESCRIPTION:
    clientID is the oauth client ID
```

The `clientID` in OpenShift must match the `clientId` registered in Keycloak. 

Now we create a client in Keycloak that allows OpenShift to authenticate external users through the Authorization Code Flow. The following parameters are finalized

| Parameter               | Value                       |
| ----------------------- | --------------------------- |
| Realm                   | `external_providers`        |
| Client ID (proposed)    | `openshift`                 |
| Protocol                | `openid-connect`            |
| Enabled                 | `true`                      |
| Public client           | `false`                     |
| Authorization Code Flow | Enabled                     |
| Valid redirect URI      | Exact URI established above |
|                         |                             |
After inspecting the complete `JSON` representation of an existing Keycloak client. Two important parameters are still required as marked below

```json
  {
    "id": "4800960b-9666-4f51-8506-5dceba4478f6",
    "clientId": "external_providers-realm",
    "name": "external_providers Realm",
    "surrogateAuthRequired": false,
    "enabled": true,
    "alwaysDisplayInConsole": false,
    "clientAuthenticatorType": "client-secret",
    "redirectUris": [], // this one
    "webOrigins": [],
    "notBefore": 0,
    "bearerOnly": true,
    "consentRequired": false,
    "standardFlowEnabled": true, // this one
    "implicitFlowEnabled": false, // this one
    "directAccessGrantsEnabled": false,
    "serviceAccountsEnabled": false,
    "publicClient": false,
    "frontchannelLogout": false,
    "attributes": {
      "realm_client": "true"
    },
    "authenticationFlowBindingOverrides": {},
    "fullScopeAllowed": false,
    "nodeReRegistrationTimeout": 0,
    "defaultClientScopes": [],
    "optionalClientScopes": [],
    "access": {
      "view": true,
      "configure": false,
      "manage": false
    }
  },
```


```json
//openshift-client.json
{
    "clientId": "openshift",
    "enabled": true,
    "protocol": "openid-connect",
    "implicitFlowEnabled": false,
    "standardFlowEnabled": true,
    "publicClient": false,
    "redirectUris": [
        "https://oauth-openshift.apps.ocp.home.arpa/oauth2callback/org-a"
    ]
}
```

Lets discuss `standardFlowEnabled` and `implicitFlowEnabled` 

OIDC has several methods, or flows, that clients or applications can use to authenticate users and receive identity and access tokens. The method depends on the type of application or client requesting access.

[OIDC Authorization Code Flow](#OIDC%20Authorization%20Code%20Flow) is explained above. For it to work, standard flow must enabled. Implicit Flow is another type of flow but it does not has refresh token and is not recommended as there is high chance that token getting leaked.


Based on the above `json`, we are create to client configuration. 

```shell
kcadm.sh create clients --target-realm external_providers \
 --truststore truststore.jks --trustpass $TRUSTPASS -f my_client.json
```

##### verify client 


```shell
kcadm.sh get clients/e5d04bc3-5710-469c-9188-4d16a7652ab5 \
 --target-realm external_providers \
 --truststore truststore.jks --trustpass $TRUSTPASS 
{
  "id" : "e5d04bc3-5710-469c-9188-4d16a7652ab5",
  "clientId" : "openshift",
  "surrogateAuthRequired" : false,
  "enabled" : true,
  "alwaysDisplayInConsole" : false,
  "clientAuthenticatorType" : "client-secret",
  "secret" : "DTxnzmQSpeYdOqTIXZzMu1b2WjD2aA4L",
  "redirectUris" : [ "https://oauth-openshift.apps.ocp.home.arpa/oauth2callback/org-a" ],
  "webOrigins" : [ "https://oauth-openshift.apps.ocp.home.arpa" ],
  "notBefore" : 0,
  "bearerOnly" : false,
  "consentRequired" : false,
  "standardFlowEnabled" : true,
  "implicitFlowEnabled" : false,
  "directAccessGrantsEnabled" : true,
  "serviceAccountsEnabled" : false,
  "publicClient" : false,
  "frontchannelLogout" : false,
  "protocol" : "openid-connect",
  "attributes" : {
    "realm_client" : "false",
    "client.secret.creation.time" : "1798458785",
    "backchannel.logout.session.required" : "true",
    "backchannel.logout.revoke.offline.tokens" : "false"
  },
  "authenticationFlowBindingOverrides" : { },
  "fullScopeAllowed" : true,
  "nodeReRegistrationTimeout" : -1,
  "protocolMappers" : [ {
    "id" : "6234e1e2-973a-434a-bcef-8a46f5f69d8b",
    "name" : "groups-mapping",
    "protocol" : "openid-connect",
    "protocolMapper" : "oidc-group-membership-mapper",
    "consentRequired" : false,
    "config" : {
      "claim.name" : "groups",
      "full.path" : "false",
      "id.token.claim" : "true"
    }
  } ],
  "defaultClientScopes" : [ "web-origins", "acr", "roles", "profile", "basic", "email" ],
  "optionalClientScopes" : [ "address", "phone", "offline_access", "organization", "microprofile-jwt" ],
  "access" : {
    "view" : true,
    "configure" : true,
    "manage" : true
  }
}
```

But in the above output Direct Grant which is another flow type is enabled. This flow type is deprecated and has very high risk of tokens getting exposed. 

```
Resource Owner Password Credentials, referred to as Direct Grant in Red Hat build of Keycloak, allows exchanging user credentials for tokens. Per current Best Current Practice for OAuth 2.0 Security (RFC 9700), this flow MUST NOT be used, preferring alternative methods such as Section 2.2.5, “Device Authorization Grant” or Section 2.2.1, “Authorization code”.
```

#### How to disable this flow?
This is just one setting, we need to update the client. Here is the procedure.

```json
// disable-directgrant.json
{
  "directAccessGrantsEnabled": false
}
```


```shell
kcadm.sh update clients/e5d04bc3-5710-469c-9188-4d16a7652ab5 \
 --target-realm external_providers \
 --truststore truststore.jks \
 --trustpass $TRUSTPASS \
 --f disable-directgrant.json --merge
```

### Keycloak claim configuration
Now client is created, but we need to configure claims so that OpenShift can query groups. Lets find what does OCP says about the claims.

```shell
[ocpuser1@ocpsrv ~]$ oc explain oauth.spec.identityProviders.openID.claims.groups
GROUP:      config.openshift.io
KIND:       OAuth
VERSION:    v1

FIELD: groups <[]string>


DESCRIPTION:
    groups is the list of claims value of which should be used to synchronize
    groups from the OIDC provider to OpenShift for the user. If multiple
    claims are specified, the first one with a non-empty value is used.
    OpenIDClaim represents a claim retrieved from an OpenID provider's tokens
    or userInfo responses.
```

There is only one information we can take from here, that groups is array of string. And how does group synchronizes? Below is the quote from document

```
spec.identityProviders.openID.claims.groups

Specifies the list of claims to use to synchronize groups from the OpenID Connect provider to OpenShift Container Platform upon user login. The first non-empty claim is used.
```

Suppose Andreas is already logged into OpenShift. A Keycloak administrator subsequently adds him to another group. But this group membership is only updated after Andreas logs out and logs in again.

##### Protocol Mapper
This topic is bit complex and new for me. All we try to do here is, mapping attributes to values. You need to know what is available for mapping. This you can find using webconsole or cli. I will show below cli method.

By default there is read-only endpoint called serverinfo where all mappers could be explored.
Below is bit involved `jq` query.
```shell
kcadm.sh get serverinfo \
 --truststore truststore.jks 
 --trustpass $TRUSTPWD \
 --fields 'protocolMapperTypes(openid-connect(*(*)))' \
 | jq '.protocolMapperTypes."openid-connect"[] \
 | select (.id=="oidc-group-membership-mapper")'
```

Below is output only for `oidc-group-membership-mapper` and this purely what is available for use, a kind of definition. Concentrate on properties

```json
{
  "id": "oidc-group-membership-mapper",
  "name": "Group Membership",
  "category": "Token mapper",
  "helpText": "Map user group membership",
  "priority": 0,
  "properties": [
    {
      "name": "claim.name",
      "label": "tokenClaimName.label",
      "helpText": "tokenClaimName.tooltip",
      "type": "String",
      "secret": false,
      "required": true,
      "readOnly": false
    },
    {
      "name": "full.path",
      "label": "Full group path",
      "helpText": "Include full path to group i.e. /top/level1/level2, false will just specify the group name. Make sure to enable this setting if your realm has a group hierarchy with duplicated group names.",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "id.token.claim",
      "label": "includeInIdToken.label",
      "helpText": "includeInIdToken.tooltip",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "access.token.claim",
      "label": "includeInAccessToken.label",
      "helpText": "includeInAccessToken.tooltip",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "lightweight.claim",
      "label": "includeInLightweight.label",
      "helpText": "includeInLightweight.tooltip",
      "type": "boolean",
      "defaultValue": "false",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "userinfo.token.claim",
      "label": "includeInUserInfo.label",
      "helpText": "includeInUserInfo.tooltip",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "introspection.token.claim",
      "label": "includeInIntrospection.label",
      "helpText": "includeInIntrospection.tooltip",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    }
  ]
}

```

Based on above, below is important

```json
    {
      "name": "full.path",
      "label": "Full group path",
      "helpText": "Include full path to group i.e. /top/level1/level2, false will just specify the group name. Make sure to enable this setting if your realm has a group hierarchy with duplicated group names.",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
    {
      "name": "userinfo.token.claim",
      "label": "includeInUserInfo.label",
      "helpText": "includeInUserInfo.tooltip",
      "type": "boolean",
      "defaultValue": "true",
      "secret": false,
      "required": false,
      "readOnly": false
    },
        {
      "name": "claim.name",
      "label": "tokenClaimName.label",
      "helpText": "tokenClaimName.tooltip",
      "type": "String",
      "secret": false,
      "required": true,
      "readOnly": false
    },
```

##### Fullpath
we do not need `full.path`, hence it will be false

| Configuration     | Resulting claim              |
| ----------------- | ---------------------------- |
| `full.path=true`  | `"groups": ["/contractors"]` |
| `full.path=false` | `"groups": ["contractors"]`  |

| Property         | Requirement                    | Proposed value |
| ---------------- | ------------------------------ | -------------- |
| `claim.name`     | Group claim name               | groups         |
| `full.path`      | Group names without hierarchy  | false          |
| `id.token.claim` | Include membership in ID token | true           |


> [!Important]
> Since we have set `full.path: "false"`  it can create a name conflict. Because there is no unique way to identify groups from LDAP and Keycloak. To avoid this, always use right naming convention


Based on above, the following json was constructed.

```json

"config": {
	"claim.name" : "groups",
	"full.path" : "false",
	"id.token.claim" : "true"
}

```

The above was constructed using the following table.
### ProtocolMapperRepresentation

| Name                              | Type              | Format |
| --------------------------------- | ----------------- | ------ |
| **id**<br>_optional_              | String            |        |
| **name**<br>_optional_            | String            |        |
| **protocol**<br>_optional_        | String            |        |
| **protocolMapper**<br>_optional_  | String            |        |
| **consentRequired**<br>_optional_ | Boolean           |        |
| **consentText**<br>_optional_     | String            |        |
| **config**<br>_optional_          | Map of [[string]] |        |

```json
{ 

	"name" : "groups-mapping",
	"protocol" : "https"
	"protocolMapper" : "oidc-group-membership-mapper",

	"config": {
		"claim.name" : "groups",
		"full.path" : "false",
		"id.token.claim" : "true"
	}

}
```

|Protocol|Purpose|
|---|---|
|HTTPS|Secures communication between OpenShift and Keycloak|
|OpenID Connect|Provides authentication and identity information|

| Attribute        | Value                          | Status |
| ---------------- | ------------------------------ | ------ |
| `name`           | `groups-mapping`               | ✅      |
| `protocol`       | `openid-connect`               | ✅      |
| `protocolMapper` | `oidc-group-membership-mapper` | ✅      |
| `claim.name`     | `"groups"`                     | ✅      |
| `full.path`      | `"false"`                      | ✅      |
| `id.token.claim` | `"true"`                       | ✅      |
Now we need to create this mapping, again for this you need API call. Here is the most appropriate

```shell
POST /admin/realms/{realm}/clients/{client-uuid}/protocol-mappers/models
```

Lets construct this now

```shell
kcadm.sh create  \
 clients/e5d04bc3-5710-469c-9188-4d16a7652ab5/protocol-mappers/models \
 -f groups-mapping.json \
 --target-realm external_providers \
 --truststore truststore.jks \
 --trustpass $TRUSTPWD

```


| HTTP method | Endpoint                                             | Purpose                   |
| ----------- | ---------------------------------------------------- | ------------------------- |
| `POST`      | `clients/{client-uuid}/protocol-mappers/models`      | Create a mapper           |
| `PUT`       | `clients/{client-uuid}/protocol-mappers/models/{id}` | Update an existing mapper |

|Component|Assessment|
|---|---|
|`create` → HTTP POST|✅|
|Client UUID|✅|
|Protocol mapper endpoint|✅|
|JSON input file|✅|
|Target realm|✅|
|Truststore|✅|

##### Verify

```shell
# get the clients
kcadm.sh get  \
 clients/e5d04bc3-5710-469c-9188-4d16a7652ab5/protocol-mappers/models \
  --target-realm external_providers \
 --truststore truststore.jks \
 --trustpass $TRUSTPWD
 
```


```json
{
  "id": "6234e1e2-973a-434a-bcef-8a46f5f69d8b",
  "name": "groups-mapping",
  "protocol": "openid-connect",
  "protocolMapper": "oidc-group-membership-mapper",
  "consentRequired": false,
  "config": {
    "full.path": "false",
    "id.token.claim": "true",
    "claim.name": "groups",
    "userinfo.token.claim": "true"
  }
}

```

Before configure OCP, lets check the claim returned. For that there is API call

```shell
GET /admin/realms/{realm}/clients/{client-uuid}/evaluate-scopes/generate-example-id-token
```

```shell
# get the token
kcadm.sh get  \
 clients/e5d04bc3-5710-469c-9188-4d16a7652ab5/evaluate-scopes/generate-example-id-token \
 -q "userId=4fb08588-f6e8-43d3-8329-b3e0f49d4aa1" \
 --target-realm external_providers \
 --truststore truststore.jks \
 --trustpass $TRUSTPWD
 
```

```json
{
  "exp" : 1798801859,
  "iat" : 1798801559,
  "jti" : "fa70ee6b-5594-d4c7-52d5-cedd4eb74d90",
  "iss" : "https://keycloak.home.arpa:8443/realms/external_providers",
  "aud" : "openshift",
  "sub" : "4fb08588-f6e8-43d3-8329-b3e0f49d4aa1",
  "typ" : "ID",
  "azp" : "openshift",
  "sid" : "Z4I4peVcmTVejz3IsucGVGIk",
  "acr" : "1",
  "email_verified" : false,
  "groups" : [ "contractors" ],
  "preferred_username" : "andreas"
}
```

## Client authentication
 
 To configure OCP to query Keycloak, from Keycloak we need a client secret. This you can retrieve using the following command

```shell
kcadm.sh get clients/e5d04bc3-5710-469c-9188-4d16a7652ab5 \
 --target-realm external_providers \
 --truststore truststore.jks --trustpass $TRUSTPASS 
```

**Side Learning: Re-generate client secret**
While doing exercise I realized I copied code in to AI Agent, hence I decide to generate client secret. Procedure is simple as long as you know the API call for it.

```shell
kcadm.sh create clients/"$CLIENTID"/client-secret \
 --target-realm external_providers 
 --truststore truststore.jks 
 --trustpass $TRUSTPASS
```

### Create a secret
Copy the secret to OCP server and create a secret. Key should be clientSecret as mentioned in `oc explain oauth.spec.identityProviders.openID`

```shell
oc create secret generic org-a-secret \
 --from-literal=clientSecret="$CLIENTSECRET" \
 -n openshift-config --dry-run=client -o yaml > 01_secret.yaml
# apply

oc apply -f 01_secret.yaml
```

#### Verify
It is good Idea to verify if the copied secret and in the secret itself are matching. You can do sha256sum of the string as shown below

```shell
# copied from Keycloak
SECRETSTR=$(printf %s "dummySecret" | sha256sum | awk '{print $1}')

# from OCP
SECRET=$(oc get secret org-a-secret -n openshift-config -o yaml | yq '.data."org-a-secret"' | base64 -d | sha256sum | awk '{print $1}')

diff -q $SECRETSTR $SECRET

```

#### Create ConfigMap
We need to install CA Certificate as config map. Below is the command for it. Only remember key should be `ca-crt` and this is clearly document when you do `oc explain oauth.spec.identityProviders.openID`


```shell
[ocpuser1@ocpsrv oidc]$ oc create configmap labca --from-file=ca.crt=/home/ocpuser1/ocp-lab/lab-base/lab-ca/lab-ca.crt -n openshift-config --dry-run=client -o yaml > 02_configmap.yaml

```

##### Verify
Optionally you can verify the CA fingerprints as shown below


```shell
openssl x509 -in ~/ocp-lab/lab-base/lab-ca/lab-ca.crt \
 -SHA256 -fingerprint -noout

# SHA256 Fingerprint=55:30:49:50:74:C8:AA:C4:82:54:5D:CD:71:03:59:F3:E4:24:C7:A8:6E:FC:EA:EC:02:C1:AB:E5:3A:E1:30:62

oc get cm labca -n openshift-config -o yaml \
 | yq '.data."ca.crt"' | openssl \
 x509 -SHA256 -fingerprint -noout

# SHA256 Fingerprint=55:30:49:50:74:C8:AA:C4:82:54:5D:CD:71:03:59:F3:E4:24:C7:A8:6E:FC:EA:EC:02:C1:AB:E5:3A:E1:30:62
```

#### Identity provider configuration
Here is the complete file updated. You need to take care on the following attributes

- OpenID - ensure case is right
- issuer:  - you will get this when you do a curl as 
```shell
curl -s --cacert lab-ca.crt https://keycloak.home.arpa:8443/realms/external_providers/.well-known/openid-configuration | jq -r .issuer
```
- claims: ensure right mapping selected
- preferredUsername: This is where conflict of username can occur. e.g. if there is sophia user in LDAP and also in Keycloak, it is not possible to avoid conflict unless you changing the mapping method. By default it is claim i.e. first one first serve, in other words, if sophia user logs in, then sophia from keycloak tries to login, it is rejected because this user is already claimed

Finally replace the oauth.yaml as shown below and watch the pods

```shell
oc apply -f <filename> --dry-run=server --validate
oc replace -f <filename>

watch oc get pods -n openshift-authentication
```


### Authentication and authorization validation
In my case, my lab is headless i.e. there is no browser and I also have HA proxy installed. So to test it you need to have similar URL handy, which is basically route published by oauth resource

```shell
https://oauth-openshift.apps.ocp.home.arpa/oauth/token/request
```

Open the URL in incognito mode and enter details as shown below. You will be also asked to change password as we have set temporary password

![](Screenshot%20From%202027-01-01%2018-54-36.png)

You will get screen copy token. Take it and paste on `cmdline` where oc is installed as shown below
