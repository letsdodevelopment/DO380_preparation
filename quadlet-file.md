# How to build a Quadlet file?

Why i'm learning this?

Because i have deployed 389ds container and i want to learn how to deploy this using quadlets.
There is another simple option `podman generate systemd` but it is deprecated, hence i decide to learn this topic.
man podman-systemd.unit is what you need to build this file.

Note: All you see is basically learned using AI. What you see below is 80% my text and 20% AI text.

Below is what i learned and documented, so that i can reuse this information in future.

## Goal: deploy 389ds container using podman using quadlets

- name: <yourChoice>
- image: quay.io/389ds/dirsrv
- create named volume for the directory data
- use mount volume for the tls and ca certificate
- create name.container file

## Where should be locate this file?
Search rootless in the man page `podman-systemd.unit`
Below is the snippet

```bash
Podman rootless unit search path
  Quadlet files for non-root users can be placed in the following directories:

     • $XDG_RUNTIME_DIR/containers/systemd/
     • $XDG_CONFIG_HOME/containers/systemd/ or 
     ~/.config/containers/systemd/ <-- # This is preferred and needs no SUDO
     • /etc/containers/systemd/users/${UID}
     • /etc/containers/systemd/users/
     • /usr/share/containers/systemd/users/${UID}
     • /usr/share/containers/systemd/users/
```

Under the synopsis section you will find systemd.unit can generate 5 types of file

```bash
SYNOPSIS
     name.artifact, name.build, name.container, name.image, name.kube, name.network, name.pod, name.volume
     • .build —— Builds a container image from a Containerfile. See podman-build.unit(5).
     • .container —— Defines and manages a single container. See podman-container.unit(5).
     • .image —— Pulls and caches a container image. See podman-image.unit(5).
     • .kube —— Deploys containers from Kubernetes YAML using podman-kube.unit(5).
     • .network —— Creates a Podman network for containers and pods. See podman-network.unit(5).
     • .pod —— Creates a Podman pod that containers can join. See podman-pod.unit(5).
     • .volume —— Ensures a named Podman volume exists. See podman-volume.unit(5).
```

The file extension .container is required to manage a single container, so now
you need to check `man podman-container.unit`

Quadlet uses an INI-style configuration format, similar to conventional systemd unit files.
The [Container] section under which container-specific parameters are defined. The configuration key used to specify the container image is Image. The configuration key used to explicitly name the container dir636 is ContainerName.

Under [Container] section container-specific parameters are defined.
Image = quay.io/389ds/dirsrv # Image is the only required key.
ContainerName = ldapforcrc # otherwise it creates systemd-$CONTAINERNAME

```ini
[Container]
Image = quay.io/389ds/dirsrv
ContainerName = ldapsrv01
```
###  Data persistence

We need two volumes, one to populate LDAP database,
which by default is located under /data and another volume
which is required to mount tls and CA certificates.

```ini
[Container]
Image = quay.io/389ds/dirsrv
ContainerName = ldapsrv01
Volume = ldapsrv01-data:/data:Z
Volume = ./ldapcerts:/data/tls:Z,ro
```

And the `./ldapcerts`looks like below

```shell
❯ tree ldapcerts
ldapcerts
└── tls
    ├── ca
    │   └── crc-labca.crt
    ├── crc-ldap.crt
    └── crc-ldap.key
```

> Side Note: How does one identifies if this bind or named volume?

Check the below entries, they are either absolute or relative paths.
A source beginning with / or . indicates a filesystem path.
In these case, it is bind volume, otherwise it is named volume


```ini
Volume = /home/ocpuser1/ldapdata:/data:Z
Volume = ./ldapdata:/data:Z

# below is named volume
Volume = ldapdata:/data
```

> Side note: how to securely type password on terminal

```bash
read -srp "enter your password: "

# -s slient, r ignore backslashes, p is for the prompt
# this password is stored in $REPLY

printf "$REPLY" | podman secret create ldapcreds -
```

### Secrets
Under the documentation of 389ds it is mentioned that `DS_DM_PASSWORD` should
be mounted as ENV. Though secret could be mounted as volume.
`man podman-container.unit` and search `--secret`, there you will find secret could be mounted as volume or env
As above, secret by name ldapcreds is created.

```ini
[Container]
Image = quay.io/389ds/dirsrv
ContainerName = ldapsrv01
Volume = ldapsrv01-data:/data:Z
Volume = ./ldapcerts:/data/tls:Z,ro
Secret = ldapcreds,type=env,target=DS_DM_PASSWORD
```


### Summary of .container file

| Section | Responsibility |
|---|---|
| `[Unit]` | Describes the service and its dependencies. |
| `[Container]` | Defines how Podman creates and runs the container. |
| `[Service]` | Controls how systemd manages the running service, including failure recovery. |
| `[Install]` | Defines how the service participates in automatic startup. |

### Install section
`man podman-systemd.unit` and inside search for `Enabling unit files`. 

> The services created by Podman are considered transient by systemd, which means they don't have the same persistence rules as regular units. In particular, it is not possible to systemctl enable them in order for  them to become automatically enabled on the next boot.To compensate for this, we need to add [Install] section in container definition unit files. 

```bash
[Install]
WantedBy=default.target
```

### Service section
The above setting is more focused on starting the service. The restart behaviour i.e. when the service crashes or stops, then service should attempt to restart and how much time in seconds, the service should before restarting. Both the settings are defined below.

`man systemd.service` and search for `/Restart=` and particularly the table describing exit causes.
Normally, an administrator must still be able to stop LDAP intentionally for maintenance.
In this case, on-failure is right fit.

```bash
[Service]
Restart=on-failure
RestartSec=10s
```

| Scenario | Automatic restart |
|---|---|
| LDAP exits with status `0` | No |
| LDAP exits with status `1` | Yes |
| Process crashes with a segmentation fault | Yes |
| Service startup times out | Yes |
| Administrator executes `systemctl --user stop` | No |

#### RestartSec
Suppose someone accidentally changes the permissions of server.key, preventing 389 DS from reading its TLS private key.
Consequently:
1. LDAP attempts to start.
2. LDAP encounters a permission error and exits.
3. Systemd attempts to restart LDAP.
4. The same error occurs again.
Repeated rapid restart attempts could trigger systemd's start-rate limit. 
Normally, operational requirement is to wait 10 seconds before attempting an automatic restart. 

Below is completely populated working .container file

```shell
mkdir -pv ~/.config/containers/systemd/
cd ~/.config/containers/systemd/
vim ldapsrv01.container
# and populate the content as mentioned
[Container]
Image = quay.io/389ds/dirsrv
ContainerName = ldapsrv01
PublishPort = 1636:3636
Volume = ldapsrv01-data:/data:Z
Volume = /home/preetam/Documents/RHCA/DO380/ldapcerts:/data/tls:Z,ro
Secret = ldapcreds,type=env,target=DS_DM_PASSWORD
Environment = DS_SUFFIX_NAME=dc=aisecops,dc=com

[Service]
Restart=on-failure
RestartSec=10s

[Install]
WantedBy=default.target
```

Now `ldapsrv01.container` is ready and copied in right location,
how to ensure .container file is turned into a service?
This is the task of podman generator and systemctl daemon-reload
But in this case, it is a rootless, we have to use psystemctl --user daemon-reload


### Pre check

```shell
# Before starting the container check who is listening on port 1636

ss -tulpn # n is for port number
❯ ss -tulpn | grep 1636
# tcp   LISTEN 0      128    *:1636             *:*    users:(("pasta.avx2",pid=68389,fd=153))
```


| Flag | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-l` | Listening sockets |
| `-p` | Process information |
| `-s` | Socket usage summary |
| `-n` | Display numeric port |

### Start the containers

```bash
systemctl --user daemon-reload
systemctl --user status ldapsrv01.container
systemctl --user enable --now ldapsrv01.container
podman logs ldapsrv01
```

### loginctl enable-linger
To ensure this service runs automatically `without user need to login` when the server or pc boots
you also need enable loginctl enable-linger

```bash
sudo loginctl enable-linger <nameOftheUser>
# check
loginctl show-user $(whoami) -p Linger
# Linger=yes
```

