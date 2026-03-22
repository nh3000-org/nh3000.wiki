We use Cloudfare`s CFSSL tool to handle out certificate chain.

Here is a link for Cloudfare ssl for linux amd64: [cfssl](https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssl_1.6.4_linux_amd64).

Here is a link for Cloudfaree ssljson for linux amd64 [cfssljson](https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssljson_1.6.4_linux_amd64)

Install these in the same directory where the certificates are going to be stored.

### Use Case

Setup NATS server and client authentication using self signed certificate.

First setup the Certificate Authority for signing the server and client requests.
## Edit ca-rootjson

    `{
    "signing": {
        "default": {
            "expiry": "262800h"
        },
        "profiles": {
            "intermediate-ca": {
                "expiry": "262800h",
                "ca_constraint": {
                   "is_ca": true,
                   "max_path_len":0
                },
                "usages": [
                    "digital signature",
                    "signing",
                    "key encipherment",
                    "cert sign",
                    "crl sign",
                    "server auth",
                    "client auth"
                ]
            },
            "server": {
                "expiry": "262800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth",
                    "digital signing",
                    "server auth"
                ]
            },
            "client": {
                "expiry": "262800h",
                "usages": [
                    "signing",
                    "digital signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
}
    `

## Edit ca-config.json

    `
    {
    "signing": {
        "default": {
            "expiry": "262800h"
        },
        "profiles": {
            "intermediate-ca": {
                "expiry": "262800h",
                "ca_constraint": {
                   "is_ca": true,
                   "max_path_len":0
                },
                "usages": [
                    "digital signature",
                    "signing",
                    "key encipherment",
                    "cert sign",
                    "crl sign",
                    "server auth",
                    "client auth"
                ]
            },
            "server": {
                "expiry": "262800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth",
                    "digital signing",
                    "server auth"
                ]
            },
            "client": {
                "expiry": "262800h",
                "usages": [
                    "signing",
                    "digital signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
    }

    `

## Edit intermediate-ca.json

    `{
      "CN": "Domain Intermediate CA",
      "key": {
      "algo": "rsa",
      "size": 2048
      },
      "names": [
     {
      "C":  "US",
      "L":  "Crestview",
      "O":  "Domain",
      "OU": "Domain Intermediate CA",
      "ST": "FL"
     }
     ],
     "ca": {
        "expiry": "262800h"
      }
    }`

Edit server-csr.json

    `
    {

    "hosts": [
        "domain.com",
        "nats://nats.domain.com",
        "127.0.0.1",
        "192.168.0.77",
        "192.168.88.6"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
            "C":  "US",
            "L":  "Crestview",
            "O":  "Domain",
            "OU": "nats",
            "ST": "Florida",
	    "OU": "nats.domain.com"
        }
    ]
    }


    `
## Edit client-csr.json

    `
    {

    "hosts": [
        "nats.domain.com",
        "127,0,0,1",
        "192.168.0.77",
        "192.168.88.6"
    
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
    {
        "C":  "US",
        "L":  "Crestview",
        "O":  "Domain",
        "OU": "nats",
        "ST": "Florida",
    "OU": "nats.domain.com"
    }
    ]
    }
    `

## Generate all certificates using CFSSL.

    `
     rm *.pem
     echo "root "
     /opt/nats/ssl/cfssl  genkey -initca ca-root-csr.json | /opt/nats/ssl/cfssljson -bare ca-root
     echo "intermediate gen"
     /opt/nats/ssl/cfssl gencert -initca intermediate-ca.json | /opt/nats/ssl/cfssljson -bare intermediate-ca
     echo "intermediate sign"
     /opt/nats/ssl/cfssl sign -ca ca-root.pem -ca-key ca-root-key.pem -config ca-config.json -profile intermediate-ca intermediate-ca.csr | 
     /opt/nats/ssl/cfssljson -bare intermediate-ca
     echo "generate server"
     /opt/nats/ssl/cfssl gencert -ca ca-root.pem -ca-key ca-root-key.pem -config=ca-config.json -profile=server server-csr.json | 
     /opt/nats/ssl/cfssljson -bare server
     echo "generate client"
     /opt/nats/ssl/cfssl gencert -ca ca-root.pem -ca-key ca-root-key.pem -config=ca-config.json -profile=client client-csr.json | 
     /opt/nats/ssl/cfssljson -bare client
     echo "sign server"
     /opt/nats/ssl/cfssl sign -ca ca-root.pem -ca-key ca-root-key.pem -config ca-config.json -profile server server.csr | 
     /opt/nats/ssl/cfssljson -bare server
     echo "sign client"
     /opt/nats/ssl/cfssl sign -ca ca-root.pem -ca-key ca-root-key.pem -config ca-config.json -profile client client.csr | 
     /opt/nats/ssl/cfssljson -bare client
     echo "caroot "
     #openssl x509 -noout -text -in ca-root.pem
     echo "intermediate "
     #openssl x509 -noout -text -in intermediate_ca.pem
     echo "server "
     #openssl x509 -noout -text -in server.pem
     echo "client "
     #openssl x509 -noout -text -in client.pem
     `

Use the certificates on the server and client.

### Update source code package nhauth with ca-root.pem, client.pem and client-key, take that line endings in the pem's are literals like "\n" 



