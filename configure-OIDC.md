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
## Configuring HTTPS for Keycloak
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
keytool -import -f /tmp/lab-ca.crt -storetype JKS -keystore truststore.jks -storepass -alias lab-ca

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
Certificate fingerprint (SHA-256): 55:30:49:50:74:C8:AA:C4:82:54:5D:CD:71:03:59:F3:E4:24:C7:A8:6E:FC:EA:EC:02:C1:AB:E5:3A:E1:30:62
```

| Validation          | Result               |
| ------------------- | -------------------- |
| Keystore type       | JKS ✅                |
| Number of entries   | 1 ✅                  |
| Alias               | `lab-ca` ✅           |
| Entry type          | `trustedCertEntry` ✅ |
| SHA-256 fingerprint | Exact match ✅        |
