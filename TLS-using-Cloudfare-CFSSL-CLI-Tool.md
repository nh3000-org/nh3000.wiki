We use Cloudfare`s CFSSL tool to handle out certificate chain.

Here is a link for root certificate generation: [Cloudfare Certificate Tool](https://github.com/cloudflare/cfssl).

### Use Case

Setup NATS server and client authentication using self signed certificate.

First setup the Certificate Authority for signing the server and client requests.

Edit ca-config.json

    `
    {
    "signing": {
        "default": {
            "expiry": "262800h"
        },
        "profiles": {
            "intermediate": {
                "expiry": "262800h",
                "ca_constraint": {
                   "is_ca": true,
                   "max_path_len":1
                },
                "usages": [
                    "digital signature",
                    "signing",
                    "key encipherment",
                    "cert sign",
                    "crl sign"
                ]
            },
            "server": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth",
                    "server auth"
                ]
            },
            "client": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
    }

    `

Edit server-csr.json

    `
    {

    "hosts": [
        "MYDNSDOMAIN",
        "127,0,0,1",
        "192.168.0.103"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
            "C":  "US",
            "L":  "Crestview",
            "O":  "New Horizons 3000",
            "OU": "nats",
            "ST": "Florida",
	    "OU": "MYDNSDOMAIN"
        }
    ]
    }

    `
Edit client-csr.json

    `
    {

    "hosts": [
        "nats.newhorizons3000.org",
        "127,0,0,1",
        "192.168.0.103"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
            "C":  "US",
            "L":  "Crestview",
            "O":  "New Horizons 3000",
            "OU": "nats",
            "ST": "Florida",
	    "OU": "MYDNSDOMAIN"
        }
    ]
    }

    `
Generate all certificates using CFSSL.

    `
    echo "root"
    cfssl  genkey -initca ca-root-csr.json | cfssljson -bare ca-root
    echo "sign"
    cfssl gencert -ca ca-root.pem -ca-key ca-root-key.pem -config=ca-config.json -profile=server server-csr.json | cfssljson -bare server
    cfssl gencert -ca ca-root.pem -ca-key ca-root-key.pem -config=ca-config.json -profile=client client-csr.json | cfssljson -bare client
    openssl x509 -noout -text -in ca-root.pem
    openssl x509 -noout -text -in server.pem
    openssl x509 -noout -text -in client.pem

`

Use the certificates on the server and client.



