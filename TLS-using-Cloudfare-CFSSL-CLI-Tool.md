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
Edit client-csr.json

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
Generate all certificates using CFSSL.

    `


`

Use the certificates on the server and client.



