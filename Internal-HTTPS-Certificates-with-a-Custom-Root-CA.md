<!-- TOC -->
  * [Create a Root CA](#create-a-root-ca)
  * [Issue Server Certificates](#issue-server-certificates)
    * [Signing the CSR with own CA](#signing-the-csr-with-own-ca)
  * [Certificate Chain](#certificate-chain)
  * [Distribution of the Root CA](#distribution-of-the-root-ca)
<!-- TOC -->

In many cases, within a company we need certificates to enable HTTPS communication for one or more internal servers.
Public Certificate Authorities (CAs) cannot issue certificates for internal hostnames or IP addresses, so the solution is to create our own Root CA.

## Create a Root CA
The Root CA acts as the authority that can issue and sign server certificates. It generates a root certificate (peritRootCA.crt) and a private key (peritRootCA.key).

```
# CA private key
openssl genrsa -out peritRootCA.key 4096

# CA certificate (valid for 10 years)
openssl req -x509 -new -nodes -key peritRootCA.key -sha256 -days 3650 -out peritRootCA.crt -subj "/C=HU/ST=Budapest/L=Budapest/O=perit/OU=IT/CN=perit.hu Root CA 2015"
```
This will create a CA key (peritRootCA.key) and a CA cert (peritRootCA.crt).

## Issue Server Certificates
With the Root CA, we can sign certificates for our internal servers.
These server certificates may include internal hostnames or IP addresses in the SAN (Subject Alternative Name) field, such as:

- *.k8s-test.perit.local
- mydb.perit.local
- 192.168.1.50

```
# Server key
openssl genrsa -out server.key 2048

# CSR
cat > server.csr.cnf <<EOF
[req]
default_bits       = 2048
prompt             = no
default_md         = sha256
distinguished_name = dn
req_extensions     = req_ext

[dn]
C=HU
ST=Budapest
L=Budapest
O=perit
OU=IT
CN=k8s-test.perit.local

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1   = *.k8s-test.perit.local
DNS.2   = mydb.perit.local
IP.1    = 192.168.1.50
EOF

openssl req -new -key server.key -out server.csr -config server.csr.cnf
```

### Signing the CSR with own CA

```
cat > server.ext <<EOF
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1   = *.k8s-test.perit.local
DNS.2   = mydb.perit.local
IP.1    = 192.168.1.50
EOF

openssl x509 -req -in server.csr -CA peritRootCA.crt -CAkey peritRootCA.key -CAcreateserial -out server.crt -days 825 -sha256 -extfile server.ext
```

## Certificate Chain

The server certificate (server.crt) is signed by the Root CA (peritRootCA.crt).
Since there is only one level in this setup (Root → Server), no intermediate CA is required.

On the server side (e.g., Nginx, Apache, Kubernetes Ingress), it is often recommended to provide a full chain file that contains both the server certificate and the Root CA certificate:

```
cat server.crt peritRootCA.crt > server-fullchain.crt
```

![](pictures/root-ca/fullchain.jpg)

## Distribution of the Root CA
In order for clients (browsers, applications, operating systems) to trust the internal certificates, the Root CA certificate (peritRootCA.crt) must be installed on every client machine as a Trusted Root Certificate Authority.
Once this is done, all certificates signed by this CA will be automatically trusted by those clients.
