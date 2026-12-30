# Private CA file

Create private CA for my CRC lab.

Steps:
- create self signed private key and certificate for root.
- validated for 5 years
- name crc-labCA
- keySize 4096
- file name
    - crc-labca.key
    - crc-labca.crt

## CA self signed certificate
Password for the lab-ca is precreated aand stored in secret.cred

```bash
openssl req -x509 -newkey rsa:4096 -keyout crc-labca.key -out crc-labca.crt \
 -subj "/CN=crc-LABCA" -days 1825 -addext basicConstraints=critical,CA:TRUE \
 -addext keyUsage=critical,keyCertSign,cRLSign \
 -passin file:ca-secret.cred
```

## CSR for the ldap
```bash
openssl req -new -newkey rsa:4096 -noenc -keyout crc-ldap.key -out crc-ldap.csr \
 -subj "/CN=crcldap.home.arpa" 
```

### Extension file crc-ldap.cnf

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:crcldap.home.arpa
```

### Sign CSR with the CA
Password for CA's private key is ready fom ca-secret.cred
```bash
openssl x509 -req -in crc-ldap.csr -out crc-ldap.crt -CAkey crc-labca.key \
 -CA crc-labca.crt -CAcreateserial -extfile crc-ldap.cnf -days 365 \
 -SHA256 -passin file:ca-secret.cred
```

#### Step to create keycloak csr and certificate
```shell
# steps for creating certificate
openssl req -new -newkey rsa:4096 -noenc -out keycloak.csr -keyout keycloak.key -subj "/CN=keycloak.home.arpa"

# contents of keycloak.cnf
    # subjectAltName = DNS:keycloak.home.arpa
    # basicConstraints = critical, CA:FALSE
    # keyUsage = digitalSignature, keyEncipherment
    # extendedKeyUsage = serverAuth

openssl x509 -req -in keycloak.csr -out keycloak.crt -CA lab-ca.crt -days 365 \
 -CAkey lab-ca.key -CAserial lab-ca.srl -SHA256 -extfile keycloak.cnf \
 -passin file:lab-ca.secret

```

| Usage              | Purpose                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| `digitalSignature` | Verifying digital signatures                                            |
| `keyEncipherment`  | Encrypting cryptographic keys                                           |
| `dataEncipherment` | Directly encrypting application data using the certificate's public key |


## Documentation
All these extensions and its information is found under `man x509v3_config`

