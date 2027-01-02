# Scenario

You are an OpenShift administrator. Your organization has an existing 389 Directory Server integrated with OpenShift authentication. Organizations wants LDAP group memberships synchronized into OpenShift.

### Requirements

- Synchronize the `developers` and `administrators` groups.
- Ensure OpenShift usernames correspond to LDAP login usernames.
- Use the existing read-only service account.
- Use encrypted LDAP communication with certificate verification.
- Preview synchronization before making changes to OpenShift.

OpenShift provides a native command to synchronize groups from an external LDAP directory and it is 

```shell
oc adm groups sync --help
```

| Description                             | Discovered functionality |
| --------------------------------------- | ------------------------ |
| Synchronize external groups             | `oc adm groups sync`     |
| Provide external provider configuration | `--sync-config`          |
| Synchronize selected groups             | `--whitelist`            |
| Exclude specific groups                 | `--blacklist`            |
| Preview changes                         | Default dry-run          |
| Apply changes                           | `--confirm`              |

## Writing `LDAPSyncConfig` schema

>The path to a sync configuration file is required in order to describe how data is requested from the external record store and migrated to OpenShift records.

This is not a exam objective. But I wish to understand how to construct this yaml file.  
Before starting how to write this file, let's start with why this file is needed. 
This file is required to sync LDAP Groups with OCP environment. 

You need reference document to write this `yaml` specifically this [LDAP sync configuration specification](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/secure-ldap_syncing_spec) There you will find the information which will help you to Establishing LDAP connectivity  

### LDAP Connectivity
There three main section in this document. 
- LDAP Connectivity
- Schema
- Groups and Users Query
- 
Below is the first section

```yaml
apiversion: v1
kind: LDAPSyncConfig
url: ldaps://ldap.home.arpa:1636
bindDN: uid=syncldap,ou=services,dc=aidevops,dc=com
insecure: false
ca: <pathToCACertFile.crt>
bindPassword:
  file: <pathToPWDFile.secret>

```

All of the above settings have `string` as schema except `bindPassword` which `v1.StringSource` schema. Under this schema, following options are available. I have selected file as my password is in the file.

| Name      | Schema |
| --------- | ------ |
| `value`   | string |
| `env`     | string |
| `file`    | string |
| `keyFile` | string |
### Schema selection
The next important topic is which schema to select.
There are three pre-defined LDAP synchronization schemas.

- rfc2307
- activeDirectory
- augmentedActiveDirectory

Fundamental difference is where to look for membership information. The below table describes them in simple language.

| Configuration              | Requires querying group entries? | Reason                                                       |
| -------------------------- | -------------------------------- | ------------------------------------------------------------ |
| `rfc2307`                  | Yes                              | Membership and group metadata                                |
| `activeDirectory`          | No                               | Membership and group identifiers are available through users |
| `augmentedActiveDirectory` | Yes*                             | But only for Group metadata                                  |

But you also need to know how are group and users schema defined in `LDAP`. 
Below is an example my LAB's `LDAP`


```shell
ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' -w $LDAPPWD -b \ 'cn=developers,ou=people,dc=aidevops,dc=com'
###################################################### 
dn: cn=developers,ou=people,dc=aidevops,dc=com
cn: developers
objectClass: top
objectClass: groupOfUniqueNames
uniqueMember: uid=anton,ou=people,dc=aidevops,dc=com
uniqueMember: uid=ben,ou=people,dc=aidevops,dc=com
uniqueMember: uid=carla,ou=people,dc=aidevops,dc=com
uniqueMember: uid=tina,ou=people,dc=aidevops,dc=com

```


Important part is `uniqueMember` and in mermaid diagram it is represented below.

```mermaid

flowchart TB

subgraph A["rfc2307"]

G1[developers] -->|uniqueMember| U1[anton]

G1[developers]  -->|uniqueMember| U2[ben]

G1[developers]  -->|uniqueMember| U3[carla]

G1[developers]  -->|uniqueMember| U4[tina]

end

```

Now let's check the user schema

```shell
ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' -w $LDAPPWD -b \
 'uid=anton,ou=people,dc=aidevops,dc=com'
#################################################
dn: uid=anton,ou=people,dc=aidevops,dc=com
uid: anton
cn: Anton Mater
uidNumber: 10004
gidNumber: 10004
homeDirectory: /home/anton
loginShell: /bin/bash
gecos: anton
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
objectClass: nsMemberOf
memberOf: cn=developers,ou=people,dc=aidevops,dc=com

#########################################################################

ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' -w $LDAPPWD \
 -b 'uid=ben,ou=people,dc=aidevops,dc=com'

#########################################################################

dn: uid=ben,ou=people,dc=aidevops,dc=com
uid: ben
cn: Ben Zen
uidNumber: 10005
gidNumber: 10005
homeDirectory: /home/ben
loginShell: /bin/bash
gecos: ben
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
objectClass: nsMemberOf
memberOf: cn=developers,ou=people,dc=aidevops,dc=com

#########################################################################
ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' -w $LDAPPWD \
 -b 'uid=carla,ou=people,dc=aidevops,dc=com'
#########################################################################
dn: uid=carla,ou=people,dc=aidevops,dc=com
uid: carla
cn: Carla Church
uidNumber: 10006
gidNumber: 10006
homeDirectory: /home/carla
loginShell: /bin/bash
gecos: carla
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
objectClass: nsMemberOf
memberOf: cn=developers,ou=people,dc=aidevops,dc=com

```

In the above, important attribute is `memberOf` and below is how the `memberOf` information is collected by `activeDirectory` schema

```mermaid

flowchart TB

subgraph B["memberOf"]

U3[tina] -->|memberOf| G2[developers]

U4[carla] -->|memberOf| G2

U5[ben] -->|memberOf| G2

U6[anton] -->|memberOf| G2

end

```

In the below diagram, augementedActiveDirectory will use the information as shown below

```mermaid

flowchart TD

O[OpenShift] --> U[LDAP User Entry]

O --> G[LDAP Group Entry]

U --> M[Membership information]

G --> N[Group name and metadata]

```


So in simple words, it will query user's `memberOf` and then also look at `displayName` of the group.

### RFC2307

For the purpose of this lab, I will show how to write `rfc2307` schema. Here is the snippet from the document. 

| Name                             | Schema       |
| -------------------------------- | ------------ |
| `groupsQuery`                    | v1.LDAPQuery |
| `groupUIDAttribute`              | string       |
| `groupNameAttributes`            | string array |
| `groupMembershipAttributes`      | string array |
| `usersQuery`                     | v1.LDAPQuery |
| `userUIDAttribute`               | string       |
| `userNameAttributes`             | string array |
| `tolerateMemberNotFoundErrors`   | boolean      |
| `tolerateMemberOutOfScopeErrors` | boolean      |

Let's start with groupsQuery. It has type `v1.LDAPQuery` and it has following schema defined

| Name           | Schema  |
| -------------- | ------- |
| `baseDN`       | string  |
| `scope`        | string  |
| `derefAliases` | string  |
| `timeout`      | integer |
| `filter`       | string  |
| `pageSize`     | integer |
#### groupsQuery

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
```

- `baseDN`  is where to start searching and `scope` is how deep you want to search, here `sub` is recursive searching.
- `derefAliases` : defines if we should follow aliases, it is set never 

#### What does dereferencing means?

Suppose we create an alias for `harry` in LDAP

```shell
dn: cn=harry,ou=engineering,dc=aidevops,dc=com
objectClass: top
objectClass: alias
objectClass: extensibleObject
cn: harry
aliasedObjectName: uid=harry,ou=people,dc=aidevops,dc=com
```


```mermaid
flowchart TD
    A["dc=aidevops,dc=com"]
    A --> B["ou=people"]
    A --> C["ou=engineering"]
    B --> D["uid=harry<br/>Actual user entry"]
    C --> E["cn=harry<br/>Alias entry"]
    E -.->|aliasedObjectName| D
    style D fill:#c8e6c9,color:#000
    style E fill:#fff3cd,color:#000
```


##### Simple explanation

| Linux                     | LDAP                   |
| ------------------------- | ---------------------- |
| Symbolic link             | Alias entry            |
| Target file               | Actual user entry      |
| Following a symbolic link | Dereferencing an alias |

Now imagine you search under `ou=engineering` on an LDAP server supporting aliases.
You encounter Harry's alias. You have two basic choices:

- **Do not dereference** — examine the alias entry itself.
- **Dereference** — follow the alias and examine Harry's actual entry. 
	This is by default always, so in the above case if you try to 
	search harry in engineering OU, it won't return `memberOf` and hence 
	may not locate the harry, if you are using `activeDirectoryExtended` schema. 
	But in our case, DN is stored in `uniqueMember` we can set it to `never`

Following is the additional learning's esp. `sub`  and `base`

| `ldapsearch -a` | Follow aliases when locating the base DN? | Follow aliases while searching underneath it? |
| --------------- | ----------------------------------------- | --------------------------------------------- |
| `never`         | No                                        | No                                            |
| `find`          | Yes                                       | No                                            |
| `search`        | No                                        | Yes                                           |
| `always`        | Yes                                       | Yes                                           |
Other settings
- `timeout`: 30 i.e. 30 seconds query can try, otherwise it will timeout and fail. Default is 0, which means it will not return error and will go in loop
- `pageSize`:  is the total number of results you can get per page. For lab it is set to `0`

#### PageSize

##### What is paging?
Imagine you execute an LDAP search that matches **2,300 users**.

**Scenario A — `pageSize: 0`**
The client requests all matching entries without pagination.

| Request | Entries requested |
| ------- | ----------------- |
| 1       | All 2,300         |
This is subject to LDAP server limits.

**Scenario B — `pageSize: 500`**
The client requests results in batches of up to 500 entries.

| Request | Entries returned | Remaining |
| ------- | ---------------: | --------: |
| 1       |              500 |     1,800 |
| 2       |              500 |     1,300 |
| 3       |              500 |       800 |
| 4       |              500 |       300 |
| 5       |              300 |         0 |

All 2,300 entries can still be retrieved.

**How does LDAP remember where to continue?**
LDAP uses something called a **paging cookie**. 

```mermaid
sequenceDiagram
    participant O as OpenShift
    participant L as LDAP
    O->>L: Request first 500 entries
    L-->>O: 500 entries + cookie
    O->>L: Request next page using cookie
    L-->>O: 500 entries + cookie
    O->>L: Continue using cookie
    L-->>O: Final entries + empty cookie
```

The empty cookie indicates that there are no further pages.

**Remember these distinctions:**

|Parameter|Controls|
|---|---|
|`baseDN`|Where to search|
|`scope`|How deep to search|
|`filter`|Which entries to select|
|`pageSize`|How many entries to retrieve per page|
|`timeout`|How long to wait for a request|

```shell
ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' \
 -w $LDAPPWD -b 'dc=aidevops,dc=com' \
 -E pr=2
```

#### groupUIDAttribute  Type string
Defines which attribute on an LDAP group entry is interpreted as the 
**unique identifier** of the group. The default value is `ldapGroupUID`.

```shell
ldapsearch -LLL -H ldaps://ldap.home.arpa:1636 \
 -D 'CN=Directory Manager' -w $LDAPPWD -b \
 'cn=developers,ou=people,dc=aidevops,dc=com'
###################################################### 
dn: cn=developers,ou=people,dc=aidevops,dc=com
cn: developers
objectClass: top
objectClass: groupOfUniqueNames
uniqueMember: uid=anton,ou=people,dc=aidevops,dc=com
uniqueMember: uid=ben,ou=people,dc=aidevops,dc=com
uniqueMember: uid=carla,ou=people,dc=aidevops,dc=com
uniqueMember: uid=tina,ou=people,dc=aidevops,dc=com
```

In the above `dn` uniquely identifies the group because 
in case tomorrow we create `developers` group inside
`engineering ou` , `cn` cannot uniquely identify this group.

```
dn: cn=developers,ou=engineering,dc=aidevops,dc=com
cn: developers
```

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
```

#### groupNameAttributes  - Type string array
Defines which attributes on an LDAP group entry are interpreted
as the **name of the group** to use for an OpenShift Container Platform group.
Referring our group schema above, we have only one option 
which is `cn` but this data is array of string.

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
  groupNameAttributes: [cn]
```

#### groupMembershipAttributes - string array
Defines which attributes on an LDAP group entry are interpreted
as the **members** of the group. The values contained in those 
attributes must be queryable by your `userUIDAttribute` field. 
In our case, it is `uniqueMember` 

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
  groupNameAttributes: [cn]
  groupMembershipAttributes: [uniqueMember]
```

### usersQuery
Now, the next section, which is more or less similar to `groupsQuery`
This section holds the template for an LDAP query that returns user entries.

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
  groupNameAttributes: [ cn ]
  groupMembershipAttributes: ["uniqueMember"]
  usersQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    pageSize: 0
```

It is similar to `groupsQuery` but where to start searching for 
users is defined here. In my case, all users are in the same OU where my groups are.

#### userUIDAttribute - Type String
Defines which attribute on an LDAP user entry is interpreted as the unique 
identifier of the user. It must correspond to values that are found from 
the `groupMembershipAttributes` field.

```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
  groupNameAttributes: [ cn ]
  groupMembershipAttributes: ["uniqueMember"]
  usersQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    pageSize: 0
  userUIDAttribute: dn # <-- this is exactly returned when the groupMembershipAttributes queries `uniqueMember`
  userNameAttributes:
```

#### userNameAttributes - Type String Array
Defines which attributes on an LDAP user entry are used, in order, 
as the OpenShift Container Platform user name of the user. 
The first attribute with a non-empty value is used. 
This should match your `PreferredUsername` setting for 
your `LDAPPasswordIdentityProvider`. The attribute to use 
as the name of the user in the OCP group record. `mail` or `sAMAccountName` 
are preferred choices in most installations. Below is user schema

```ini
# User anton schema
dn: uid=anton,ou=people,dc=aidevops,dc=com
uid: anton
cn: Anton Mater
uidNumber: 10004
gidNumber: 10004
homeDirectory: /home/anton
loginShell: /bin/bash
gecos: anton
objectClass: top
objectClass: account
objectClass: posixAccount
objectClass: shadowAccount
objectClass: nsMemberOf
memberOf: cn=developers,ou=people,dc=aidevops,dc=com
```

And here is what OCP says

```shell
oc explain oauth.spec.identityProviders.ldap.attributes.preferredUsername
GROUP:      config.openshift.io
KIND:       OAuth
VERSION:    v1

FIELD: preferredUsername <[]string>


DESCRIPTION:
    preferredUsername is the list of attributes whose values should be used as
    the preferred username.
    LDAP standard login attribute is "uid"

```


```yaml
rfc2307:
  groupsQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    filter: "(objectClass=groupOfUniqueNames)"
    pageSize: 0
  groupUIDAttribute: dn # attribute is string type
  groupNameAttributes: [ cn ]
  groupMembershipAttributes: [ uniqueMember ]
  usersQuery:
    baseDN: "ou=people,dc=aidevops,dc=com"
    scope: sub
    derefAliases: never
    timeout: 30
    pageSize: 0
  userUIDAttribute: dn # <-- this is exactly returned when 
  # the groupMembershipAttributes queries `uniqueMember`
  userNameAttributes: [uid]
```

We are done with `LDAPSynConfig` file, the attributes `tolerateMemberNotFoundErrors` 
and `tolerateMemberOutOfScopeErrors` are not used 
because default value is false and it is recommended to use this flag with caution.


```yaml
apiVersion: v1
kind: LDAPSyncConfig
url: ldaps://ldap.home.arpa:1636
bindDN: uid=syncldap,ou=services,dc=aidevops,dc=com
bindPassword:
  file: /home/ocpuser1/ocp-lab/lab-base/ldap-infra/secrets/bindpwd.cred
insecure: false
ca: /home/ocpuser1/ocp-lab/lab-base/lab-ca/ca-lab.crt

rfc2307:
  groupsQuery:
    baseDN: ou=people,dc=aidevops,dc=com
    scope: sub
    derefAliases: never
    timeout: 30
    pageSize: 0
    filter: "(objectClass=groupOfUniqueNames)"
  groupUIDAttribute: dn
  groupNameAttributes: [cn]
  groupMembershipAttributes: [uniqueMember]
  usersQuery:
    baseDN: ou=people,dc=aidevops,dc=com
    scope: sub
    derefAliases: never
    timeout: 5
    pageSize: 0
  userUIDAttribute: dn
  userNameAttributes: [uid]
```

This is the file which you can use to check if all looks right before creating cronjob. 

## Whitelist

We are currently authorizes synchronization of exactly two LDAP groups:

- `developers`
- `administrators`

Any additional groups created in LDAP must remain excluded until explicitly approved.
We can define which groups to be synced using `--whitelist=/path/to/allowlist.txt`
The file `allowlist.txt` contains `dn` entries of the groups we need to sync

```shell
# contents of allowlist.txt 
cn=developers,ou=people,dc=aidevops,dc=com
cn=administrators,ou=people,dc=aidevops,dc=com
```

|Parameter|Purpose|
|---|---|
|`groupUIDAttribute: dn`|Uniquely identifies the LDAP group|
|`groupNameAttributes: [cn]`|Determines the resulting OpenShift group name|

### Dry run

Dry run will give us an overview what is changing.

```shell
oc adm groups sync --whitelist allowlist.txt --sync-config manualrun_LDAPSyncConfig.yaml 

```

```yaml
apiVersion: v1
items:
- apiVersion: user.openshift.io/v1
  kind: Group
  metadata:
    annotations:
      openshift.io/ldap.sync-time: 2027-01-02T11:39:5800100
      openshift.io/ldap.uid: cn=developers,ou=people,dc=aidevops,dc=com
      openshift.io/ldap.url: ldap.home.arpa:1636
    creationTimestamp: "2026-12-19T12:36:11Z"
    labels:
      openshift.io/ldap.host: ldap.home.arpa
    name: developers
    resourceVersion: "4098766"
    uid: 79a204b7-664d-42b7-bea1-d188ea68524c
  users:
  - anton
  - ben
  - carla
  - tina
- apiVersion: user.openshift.io/v1
  kind: Group
  metadata:
    annotations:
      openshift.io/ldap.sync-time: 2027-01-02T11:39:5900100
      openshift.io/ldap.uid: cn=administrators,ou=people,dc=aidevops,dc=com
      openshift.io/ldap.url: ldap.home.arpa:1636
    creationTimestamp: "2026-12-19T12:36:12Z"
    labels:
      openshift.io/ldap.host: ldap.home.arpa
    name: administrators
    resourceVersion: "4098768"
    uid: a67ee9c2-dd9d-4f05-9551-da6d5989e264
  users:
  - harry
  - ron
  - emma
kind: List
metadata: {}

```


Now run with flag `--confirm`, and you will see the required groups synced

```shell
oc adm groups sync \
 --whitelist allowlist.txt \
 --sync-config manualrun_LDAPSyncConfig.yaml \
 --confirm
############################
group/developers
group/administrators
```

