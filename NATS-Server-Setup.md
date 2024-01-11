# Create Environment

We use the go language for our base language.  Follow go installation instructions for your platform here. It is possible that this will be done once for the server (If you are compiling the NATS server) and once for the client that will compile the NH3000 binaries.

[GO LANGUAGE INSTALL](https://go.dev/doc/install)

Test your go installation by executing `go version`

# Setup Directories 

You can server NATS from any popular cloud provider, your network, even a consumer network.

## /opt/nats

Top directory to hold the binaries, configurations and startup scripts.

## /opt/nats/bin

Directory to nats-server binary.

## /opt/nats/jetstream

Directory to hold persistence objects.

## /opt/nats/ssl

Directory for SSL certificate generation and storage.

# Get NATS Binaries Platform Specific

Choose to either download or build the binaries.

The binaries are here [NATS Download](https://nats.io/download/).  The examples are for amd64 architecture.

cd /opt/nats/bin

curl  https://github.com/nats-io/nats-server/releases/download/v2.10.7/nats-server-v2.10.7-linux-386.zip

Extract the files to the bin directory.  We rename the binary for convenience purposes to nats-server.

It is a good idea to also download a client for testing the nats configuration but is optional.

Here are the client sources [NATS Client Sources](https://nats.io/download/). This will require a working go environment. Compiling the go client is optional and used for testing the nats server.

For example we use:

/home/USER/go/github.com

As a basis for all things go source code.

Use git to download the source.

git clone https://github.com/nats-io/nats.go.git

Compile and install the client.

  
go build nats.go

cp nats.go /usr/bin



# Create the Encryption Keys

We use Cloudfare SSL to create the keys which will be used across the platform for TLS and encryption

cd /opt/nats/ssl

curl https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssl_1.6.4_linux_amd64 

curl https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssljson_1.6.4_linux_amd64


Your need both binaries, rename these binaries for ease of use.

Create the configuration files.

Edit ca-config.json

 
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

                  `  "digital signature",

                    "signing",

                    "key encipherment",

                    "cert sign",

                    "crl sign",

                    "server auth",

                    "client auth"

                ]

            }},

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

Edit nano ca-root-csr.json


    {
    "CN": "nats.MYDOMAIN",
    "hosts": [
        "MYDOMAIN",
        "www.MYDOMAIN",
        "https://www.MYDOMAIN",
        "nats://nats.MYDOMAIN",
        "192.168.0.1100",
        "192.168.88.100",
        "127.0.0.1"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
            "C":  "MYCOUNTRY",
            "L":  "MYCITY",
            "O":  "MYCOMPANYNAME",
            "OU": "WWW",
            "ST": "MYSTATE"
        }
    ]
    }

Edit client-csr.json

    {

    "hosts": [
    "nats.newhorizons3000.org",
    "127.0.0.1",
    "192.168.0.5",
    "192.168.88.232"
    
    ],
    "key": {
    "algo": "rsa",
    "size": 2048
    },
    "names": [
    {
        "C":  "MYCOUNTRY",
        "L":  "MYSTATE",
        "O":  "MYCOMPANY",
        "OU": "nats",
        "ST": "MYSTATE",
        "OU": "nats.MYDOMAIN"
    }
    ]
    }

Edit intermediate-ca.json

    {
    "CN": "MYCOMPANYNAME CA",
    "key": {
    "algo": "rsa",
    "size": 2048
    },
    "names": [
    {
      "C":  "MYCOUNTRY",
      "L":  "MYCITY",
      "O":  "MYCOMPANYNAME",
      "OU": "MYCOMPANYNAME CA",
      "ST": "FMYSTATE"
    }
    ],
    "ca": {
    "expiry": "262800h"
    }
   }


# Create a NATS Server Instance


cd /opt/nats/

nano nats.conf


Edit the nats.conf 



    port: 4222

    #debug: true

    http_port: 8222

    #trace: true

    #trace_verbose: true

    tls: {

     insecure: true

     cert_file: "/opt/nats/ssl/server.pem"

      key_file: "/opt/nats/ssl/server-key.pem"

      ca_file: "/opt/nats/ssl/nh3000-ca-root.pem"

    }

    jetstream: {
    
    store_dir: "/opt/nats/"

    max_mem_store: 1G

    max_file_store: 1G

    }

    authorization {

       natsoperator = {

       publish = ">"

       subscribe = ">"

      }

       users = [

        { user: "natsadmin",  password: "PASSWORD"},

        { user: "natsoperator", password: "PASSWORD", permissions: $natsoperator},    

        { user: "BIGPASSWORD@newhorizons3000.org"}

      ]

    }

    accounts: {

     SYS: {users: [

            { user: "myadmin", password: "PASSWORD" }

        ]
    },
    }

    system_account: SYS







