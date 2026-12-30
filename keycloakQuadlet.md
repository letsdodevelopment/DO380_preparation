# Create quadlet file for keycloak
I have installed and configured keycloak. That installation document is coming soon. Here I would like to consolidate my understanding on how to create this file. I already learned how to create a service out `.container` file.

**Requirement:** 
Configure Keycloak as a service to run independently of interactive login sessions, automatically start after a `VM` reboot and recover or recover from unexpected failures.

First decision I need to take whether this user-level or system-level service. Since I have configured keycloak to run under service account `kcsvc` and this service is required for system-wide whose lifecycle should be managed independently of which user this service is configured. By default, system-level service run under root, but we want to run it under `kcsvc` . For this, there is section under services, called as User or Group. Below is the first entry

## Service
```ini
[Service]
User=kcsvc
```
Now next is how do we manage service failure, for that there are two settings. One is when to restart a service and how long to wait before attempting restart.

```ini
[Service]
User=kcsvc
Restart=on-failure
RestartSec=10s
```
The restart behavior is in detailed in explained in man pages of `systemd.service`. But the service will not restart when the exit code or signal is clean. And it will wait 10 seconds before attempting to restart. Now we need to start the service, to start the service esp Keycloak it is started `sudo --user=kcsvc /opt/rhbk-26.6.10/bin/kc.sh start --optimized` . Since already have `User` configured, we just need to use the following

```ini
[Service]
User=kcsvc
Restart=on-failure
RestartSec=10s
ExecStart=/opt/rhbk-26.6.10/bin/kc.sh start --optimized
```
Everything needs or required on `[Service]` section is found and explained in man pages of `systemd.service`.

We got almost everything covered in `[Services]` section. Now how to start the service when the system boots, to start the service we have 

## Install
Here we will mention the service should start when system start. Install is only used to enable or disable service. 
As per man pages `A symbolic link is created in the .wants/ or .requires/ directory of each of the listed units when this unit is installed by systemctl enable`

```ini
[Service]
User=kcsvc
Restart=on-failure
RestartSec=10s
ExecStart=/opt/rhbk-26.6.10/bin/kc.sh start --optimized

[Install]
WantedBy=multi-user.target
```
So when the system boots it checks what is under wants or requires folder and attempt to start. You see the files here

`ls -l /etc/systemd/system/multi-user.target.wants/`

### Which services are started at boot time
But this does not mean that only these services are started, because other targets can start and dependencies can start additional services.

| What you want to discover                      | Command                                                    |
| ---------------------------------------------- | ---------------------------------------------------------- |
| Services configured for automatic startup      | `systemctl list-unit-files --type=service --state=enabled` |
| Dependencies of the multi-user target          | `systemctl list-dependencies multi-user.target`            |
| What actually happened during the current boot | `journalctl -b`                                            |
