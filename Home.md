# Version 1

## Secure your communications.

## When it matters. 

It matters NOW!

Public infrastructure is compromised. Back doors are real, your data is at risk to prying eyes, even though it says it is secure. Mail servers do not store encrypted mail messages.  Only the transport layer IE: https:// is encrypted but your message is stored clear text.  If they ask for you to create an encryption key set, it means they can decrypt your mail.

Use this transparent software to ensure private communications. 

If you have a key-logger installed on your device, your screwed, but other than that, your communications are safe.

Use a private server for storing and distributing encrypted messages or just encrypt some text for use in email and other applications.

Use our server for testing and move to your own server.

Take complete control over your privacy.  It's a little harder than social media posts, but your message is private.  Social media can be used by using the Enc/Dec to encrypt the message with you private password.

The behavior is to automatically copy to and from the clipboard when Enc/Dec is opened.

Changing languages requires an app restart.

Here are some binaries [New Horizons 3000](https://newhorizons3000.org/?p=1)

### This is an encryption tool!

# Encryption Fundamentals

Use social media to post an article.  This established a basis for obtaining the 24 byte key for Encryption/Decryption purposes.

Now using a predetermined formula to establish the starting point for the key. Say, the first letter of each word, or use day of week to index the text, or whatever creative methods you wish to employ.

Use the key to encrypt the message and then use email, text messaging or an app to send the encrypted message.

Using DNS has it advantages, like re-homing servers without client intervention. Or disadvantages by letting your ISP know the sites you visit.  Use a public IP address instead of DNS to circumvent this but it it not perfect.  Even though you use secure DNS the provider knows where your going. 

Our solution is to provide Peer-to-Peer encryption, so your data at rest in the NATS server or E-mail, or social media is encrypted.

Changing languages requires an app restart.

# User Interface

Default Password - 123456

Pass Reset - Resets the local password hash

Settings - Define password requirements

Certificates - Provide method for swapping out certificates

Logon - Load the settings and allow edit

Messages - Send and receive messages encrypting using queue password

Enc/Dec - Provide encryption services with shared password

The only thing not editable is the MySecret field in data.go.  It is used to encrypt file storage on device.  The app needs to be recompiled to change this.

Keep messages truly private by sharing the Queue Password secret between parties, or use a common password.

# Roadmap

Alpha - Security and NATS configurations.

Beta 1 - Working on Linux Desktop

Beta 2 - Working on Android

Beta 3 - Add languages English (done), Spanish (done), Chinese and Japanese

Version 0 - Working with fresh pull of nata.go and fyne.io to include PR's

Version 1 - Production ready 

# Typical Use Cases

You want to ensure secure communications within a cell.  Set a time for clients to be logged in.  If your in 1 time zone it is easy otherwise set a time based on UTC.  Have the clients logon and post an arrival message. Do your communications and log out of application.

Its not easy. There are a number of required stack elements required:

* Nats Server with SSL Certificates (Self Signed)

* Ability to change some go source code

* Ability to cross compile to supported platforms

* Ability to deploy your App securely

# Why NH3000 was created

Everyone has the right to communicate without being overheard. Digital forms of communication has become the normal in this day and age.  Most people think that communications are safe because traffic to and from the server is encrypted.  This is not true!

Many email providers reject communications that contain encrypted files claiming it is "For Your Own Safety".  This app allows you to create an encrypted string to send as an email body to circumvent this restriction.

Once your data hits the server it is decrypted and stored somehow.  This is in a database for a directory structure or both.  Since you do not own the hard drive it is up to the owners of the platform to safeguard your data.  This data is a resource and is usually sold for its intrinsic value.

Large platforms include these analytics as part of their business plan.  Whether it is for advertising or accumulated demographic information, your information is being harvested.

Google just announced end-end encryption for gmail claiming data at rest cant be decrypted on their servers, but it is not in general availability yet.  This is a step forward but only applies to google users.  Once the email leaves google to say hotmail, it is plain text.

NH3000 is an attempt to liberate communications between parties, so that it is truly private.  These practices will make it extremely difficult to decode the messages between compartments while all compartments are served from a server.  NH3000 exists in source code format to assist organizations that require private and secure communications in a compartmentalized environment.

Design considerations include:

* Ability to run private server that stores the information in memory and or persist to storage
* Use trusted infrastructure such as go programming language and nats
* Create application that can be audited and customized
* Provide cross platform environment and deployment strategies  

Storage persistence is done in Jetstream.  All messages are encrypted on the client using a common queue password.

Jetstream Queue - queuename

                  MESSAGES.messages

                  messages.log
                  
                  messages.nodeuuid

                  messages.info

Where message represents subjects and alias represents users. 

Example of nats usage

15 1    * * *   root    systemctl restart nats

# Go Programming Language

Go is a product of google.  We choose go because of its tooling and open source direction.  Go cross-compiles for every know platform and architecture.  There are no pre-compiled libraries used by applications, everything is source code and therefore audit-able.  This creates an environment which you control. There are many more reasons supporting go, but these tick the big boxes.

Here is a top link to go:  [GO Programming Language](https://go.dev/)

Your going to need this to create secure communications channel.  The go compiler will create a deploy-able for your application.  You will create a  platform specific or multi-platform deploy-able for Windows, Apple, Linux, Android or MAC.  This allows a complete setup for the target platform including the password hash  and a configuration file for ease of setup.  The user can change their password upon loading and retain application setup. Distribute a bare bones app and provide credentials in a secure method of your choosing.

# Trusted Providers

[Go Programming Language](https://go.dev/dl/)
- https://golang.org/doc/code.html to learn how to organize your Go workspace
- https://golang.org/doc/effective_go.html be more effective at writing Go
- https://golang.org/ref/spec learn more about the language itself
- https://golang.org/doc/#articles a lot more reading material

[NATS Communications](https://github.com/nats-io/nats-server/)

[Fyne Cross Compatibility](https://github.com/fyne-io/)

[Cloudfare SSL Tools](https://www.cloudflare.com/)

# Recompile Considerations

To create a standalone secure communications network, you will need:
* A nats server with a public ip address
* Three certificates copied to data.go with correct line endings
* The client recompiled for you environment
* Start on desktop to get nonce and compile it in for encryption, erase the config.json after compile and rerun

In data.go modify the defaults in data.go then recompile the application and deploy.

This is a deployment for those who wish to secure communications.  It can be very complicated but here are some tools to ease the experience.

Encryption includes data at rest, data on the go and the source code to modify at will.

# NATS Connective Technology

NATS was chosen to provide basic messaging infrastructure.  It provides all the features required for the project.  Security for multi-tenancy, agile for flexible deployment and ability to audit code.

Here is the top link for NATS: [NATS Connective Technology](https://nats.io/)

# NATS Deployment Strategy

[Deployment Summary](https://github.com/nh3000-org/nh3000/wiki/Deployment-Considerations)

NATS provides various deployment methods. Here is one we think is good. Synchronized servers with memory only persistence.  our primary synchronization server is hosted at Oracle for free. Our edge servers where messages are posted and read reside in a country of origin.Since you are in control any choice that suits requirements is acceptable.

Here is the top link to Oracle:  [Oracle Cloud](https://www.oracle.com/cloud/sign-in.html)

Setup a NATS server here to provide synchronization service should a node fail.  This will allow a new node to be created and linked to journal messages to the node.

Our server is setup to store messages and can be replayed using a NATS client on the command line.

Use IP-Address access to eliminate DNS lookup for the master server.

Each node is a primary contact for a geographic location.These nodes funnel traffic to subscribers and persists to the master.

A critical part of securing your server involves proper setup.  TLS is the preferred method for safeguarding communications.  This involved creating a root certificate for the servers.  Each deployment gets its own root certificate and each client uses this certificate to secure communications to the node.

Here is a link for root certificate generation:  [Cloudfare Certificate Tool](https://github.com/cloudflare/cfssl)

Follow these instructions for certificate management [TLS Certificate Management](https://github.com/nh3000-org/nh3000/wiki/TLS-Security-Using-CFSSL)

     1. Create ca-config.json
     2. Create client-csr.json
     3. Create server-csr.json
     4. Run these commands
     5. Use the ca-root.pem  and server-key.pem and server.pem to start your nats server
     6. Use the ca-root.pem and client-key.pem and client.pem on your clients
     7. Start the server
     8. Connect with client

The above code is for self signed certificates.  

The Certificates should be stored in you config.json file which is distributed with the application.
    `
A design consideration would be to keep the servers private.  An example would be a private ip range. Then traffic would never lease your network. You could provide vpn services to accomplish this.  Or, you can setup a proxy or create a custom api.  As you can see, the options are robust enough to provide any level of security you wish.ORDERS

Setup the NATS server for your favorite platform, the newly created certificate will be used here for communications.

Here is a link to pre-compiled binaries:  [NATS Binaries for Server](https://nats.io/download/)

Use a binary or create your own by compiling for a specific platform and architecture.

Here is sample config file for the MASTER server for redundancy  using Jetstream.

    `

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
#  insecureskipverify: true
#  verify_and_map:   false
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
   publish = "events.*"
   subscribe = "events.*"
   }
  natscommands = {
   publish = "commands.*"
   subscribe = "authorizations.*"
   }
  natsdevices = {
   publish = "devices.>"
   subscribe = "devices.*"
  }
  natsauthorizations = {
   publish = "authorizations.>"
   subscribe = "authorizations.*"
  }
  users = [
    { user: "natsadmin",  password: "hjscr44iod"},
    { user: "natsoperator", password: "hjscr44iod", permissions: $natsoperator},    
    { user: "natsevents", password: "PASSWORD", permissions: $natsevents},
    { user: "natscommands", password: "PASSWORD", permissions: $natscommands},
    { user: "natsdevices", password: "PASSWORD", permissions: $natsdevices},
    { user: "natsauthorizations", password: "PASSWORD", permissions: $natsauthorizations},
    { user: "uufoilsjkdsjfksdfiuiujsdf@newhorizons3000.org"}
  ]
}

accounts: {
 SYS: {users: [
            { user: "myadmin", password: "hjscr44iod" }
        ]
    },
}
system_account: SYS

    ` 

Start the MASTER server:

    `
    #!/bin/sh
    /opt/nats-server/nats-server -D   -js -c /opt/nats-server/nats.conf

     #!/bin/sh
     pwd
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem  consumer delete Announcements MONITOR 
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem stream delete Announcements
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem stream add Announcements --subjects "Announcements.*" --ack --max-msgs=-1 --max-bytes=-1 --max-age=1y --storage file --retention limits --max-msg-size=-1 --discard=old
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem  consumer add Announcements MONITOR --filter '' --ack none --target monitor.Announcements --deliver last --replay instant
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem  consumer info
     /opt/nats-cli/cli/nats -s 192.168.0.164 --tlsca=/opt/nats-server/ssl/ca.pem  stream info
    .


 Here is a NATS configuration for a NODE server to publish and subscribe:

    `# NODE NATS Server TLS Configuration
     #listen ['0.0.0.0:4222', '[::1]:4222' ]
     server_name: nats.xxxx.org
     debug: true
     port: 4222
     https_port: 8222
     tls: {
         cert_file: "/opt/nats-server/ssl/server.pem"
         key_file: "/opt/nats-server/ssl/server-key.pem"
         #    insecure: true
         verify_and_map: false
         timeout: 2
     }

     jetstream: {
         store_dir: "/opt/nats-server/storage"
         max_mem: 1G
         max_file: 1G
     }
     authorization {
        users = [
            { user: hkhjds88sfhjjhjkiikjhsdf87ew098,  password: nnhfnhhnkxzseolikjkkj45},
            { user: "uufoilsjkdsjfksdfiuiujsdf@newhorizons3000.org"}
        ]
     }

     accounts: {
        SYS: {
            users: [
                { user: NatsOperator, password: anothersecuritycode }
            ]
        },
    }

    system_account: SYS


    cluster {
        name: NHCluster
        listen: 0.0.0.0:5222
        authorization {
        user: MyUserName
        password: MyUserPassword
        timeout 0.5
    }
    routes = [
        nats-route://MyUserName:MyUserPassword@masteripaddress:5222
    ]

    }
`

Start the NODE server:

    `
    /opt/nats-server/nats-server -D   -js -c /opt/nats-server/nats.conf
    `

Create a message stream and associated encryption/decryption password.

Now clients can subscribe to the queue and publish encrypted messages.

JetStream provides distributed persistence.

Remember the data being saved by JetStream is encrypted.

# Simple Message Queue which is the Scope of Client (NO JETSTREAM)

This is the most secure NATS because when the server restarts all messages are lost.

WIP Add message translator to look for ERASE command to restart server.

If the server is compromised, the ERASE command can be sent for the reset.

Decide what message queue will be the  default for the clients.  This clients will connect to this queue as a default and may add additional queues as needed.  In any case the queue name and password must be shared so clients can decrypt the messages.

Now any client can wildcard subscribe to announcements and use the provided password to publish, subscribe and decode messages.

Install a NATS CLI on your server machine:

Here is link to the download page:  [NATS Client](https://nats.io/download/)

We recommend a message queue for each compartment.  An example would be as follows:

* announcements
* announcements.infrastructure
* announcements.events
* announcements.version
* testing

The application queue would be announcements and the application  appends > to  to get all the announcements while announcements.events would use only the announcements.events.  The password would be for the announcements queue.

For manual systems testing, on your node create the message queues by creating a shell script and executing each process as a separate thread:

* nats -s NODEIPADRESS --tlsca CAROOOT.pem sub announcements
* nats sub announcements.infrastructure
* nats sub announcements.events
* nats sub announcements.version
* nats sub testing

I would distribute the clients with the testing subscription. The users can switch to a production subscription by editing options within the client. Of course they will need the password, which is up to you to distribute.

Now any client can wildcard subscribe to announcements and use the provided password to publish and subscribe

Install a NATS CLI on your local machine:

Here is link to the download page:  [NATS Client](https://nats.io/download/)

Lets make sure the server is running using the NATS CLI connect from your local machine:

    `
    ./nats  -s yournodeip --tlsca=yournodeca.pem  account info
    `

# Build Application
# Distribute Production

For iOS or Android devices, bring device to fulfillment center on a not networked computer attach and install using USB connection. 

For mac, windows or linux distribute a zip file for installation.

Include config.json in app and provide default password that needs to be changed before proceeding.

# Deployment Strategies for NH3000
# Desktop Deployment
# Mobile Deployment


