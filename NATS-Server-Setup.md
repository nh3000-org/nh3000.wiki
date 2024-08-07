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

## Edit ca-config.json

 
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

## Edit ca-root-csr.json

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

## Edit client-csr.json

    {
    "hosts": [
    "nats.newhorizons3000.org",
    "127.0.0.1",
    "192.168.0.100",
    "192.168.88.100"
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

## Edit intermediate-ca.json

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
      "ST": "MYSTATE"
    }
    ],
    "ca": {
    "expiry": "262800h"
    }
   }

## Edit server-csr.json

    {

    "hosts": [
        "nats.MYDOMAIN",
        "nats://nats.MYDOMAIN",
        "127.0.0.1",
        "192.168.0.100",
        "192.168.88.100"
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
            "OU": "nats",
            "ST": "MYSTATE",
	    "OU": "nats.MYDOMAIN"
        }
    ]
    }

## Generate the Certificates

## Edit gencert.sh


    rm *.pem
    echo "root "
    /opt/nats/ssl/cfssl  genkey -initca ca-root-csr.json | /opt/nats/ssl/cfssljson -bare nh3000-ca-root
    mkdir /usr/share/ca-certificates/nh3000
    openssl x509 -outform der -in nh3000-ca-root.pem -out nh3000-ca-root.crt
    cp nh3000-ca-root.crt /usr/share/ca-certificates/nh3000
    nano /etc/ca-certificates.conf
    update-ca-certificates
    echo "intermediate gen"
    /opt/nats/ssl/cfssl gencert -initca intermediate-ca.json | /opt/nats/ssl/cfssljson -bare intermediate-ca
    echo "intermediate sign"
    /opt/nats/ssl/cfssl sign -ca nh3000-ca-root.pem -ca-key nh3000-ca-root-key.pem -config ca-config.json -profile intermediate-ca 
      intermediate-ca.csr | /opt/nats/ssl/cfssljson -bare intermediate-ca

    echo "generate server"
    /opt/nats/ssl/cfssl gencert -ca nh3000-ca-root.pem -ca-key nh3000-ca-root-key.pem -config=ca-config.json -profile=server server-csr.json 
       | /opt/nats/ssl/cfssljson -bare server
    echo "generate client"
    /opt/nats/ssl/cfssl gencert -ca nh3000-ca-root.pem -ca-key nh3000-ca-root-key.pem -config=ca-config.json -profile=client client-csr.json 
      | /opt/nats/ssl/cfssljson -bare client
    echo "sign server"
    /opt/nats/ssl/cfssl sign -ca ca-root.pem -ca-key ca-root-key.pem -config ca-config.json -profile intermediate_ca intermediate_ca.csr | 
    /opt/nats/ssl/cfssljson -bare intermediate_ca
    /opt/nats/ssl/cfssl sign -ca nh3000-ca-root.pem -ca-key nh3000-ca-root-key.pem -config ca-config.json -profile server server.csr | 
    /opt/nats/ssl/cfssljson -bare server
    echo "sign client"
    /opt/nats/ssl/cfssl sign -ca nh3000-ca-root.pem -ca-key nh3000-ca-root-key.pem -config ca-config.json -profile client client.csr | 
    /opt/nats/ssl/cfssljson -bare client
    echo "caroot "
    openssl x509 -noout -text -in ca-root.pem
    echo "intermediate "
    openssl x509 -noout -text -in intermediate_ca.pem
    echo "server "
    openssl x509 -noout -text -in server.pem
    echo "client "
    openssl x509 -noout -text -in client.pem

Make the gencert.sh executable and run.  The certificates are stored in the /opt/nats/ssl directory for use in the nats.conf file.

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
       natsevents = {
       publish = "events.>"
      }
       natscommands = {
       publish = "commands.>"
      }
       natsdevices = {
       publish = "devices.>"
       subscribe = "devices.>"
      }
       users = [
        { user: "natsadmin",  password: "PASSWORD"},
        { user: "natsoperator", password: "PASSWORD", permissions: $natsoperator}, 
        { user: "natsevents", password: "PASSWORD", permissions: $natsevents},
        { user: "natscommands", password: "PASSWORD", permissions: $natscommands},
        { user: "natsdevices", password: "PASSWORD", permissions: $natsdevices},   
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

## Edit startnats.sh

    #!/bin/sh
    /opt/nats/bin/nats-server --trace -c /opt/nats/nats.conf

Make startnats.sh executable and run it.

A nats server should run with messages on the console.  If things are not working use the debug and trace options in nats.conf. These options are commented out by default as a busy server can spo0l a lot of files

## Edit nats.service in /etc/systemd/system.

    [Unit]
    Description=NH3000 NATS Cloud Messaging
    [Service]
    Type=Simple
    ExecStart=/opt/nats/startnats.sh
    [Install]
    WantedBy=multi-user.target

Run

    systemctl enable nats.service
    systemctl start nats.service
    systemctl status nats.service

A nats server is running using your self signed certificate answering on nats://nats.MYDOMAIN:4222

Test this with the natscli




