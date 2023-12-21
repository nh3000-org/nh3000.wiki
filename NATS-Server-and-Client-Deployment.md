## Deployment Considerations
 
All deployment strategies require a compilation of the source code for the target platform. There are some scripts in the root source code directory for this process.

The client is designed to be used as a Desktop, or Mobile application. There are many ways to deploy the client. Here are some scenarios:

1.  Setup a simple web server that provides a download link to the applications.
2.  Distribute a USB drive with the applications.
3.  Provide setup services in a private controlled environment.

## How Does The Client Work

The client encapsulates the configuration settings. File nhauth.go is used to store the authentication settings and nhpref.go for most other server related settings for recall and use. This make distributing an application much easier. While you may decide to provision the application in a different way, especially if using the app stores.  Our demo applications have the settings encoded to use our test server. 

Interestingly enough, LoRa can be used for your network, however the NATS server must be public to the LoRa network.  This is way beyond the scope of this document.

We will side load the app from a private source. IE our own private web site. We would not want the app listed in any app store, it is for very specialized private communications.

The application requires logging in to access the built in configuration data. The data is encrypted and written to a config.json file. Since this file is encrypted it is safe from prying eyes.

After logging in the first time using the default password of "123456", it may be wise to change the default password and encrypt the settings again on the file system. You can review the password requirements on the settings tab. Also all configurations are editable on the Logon tab. This makes the application robust and changeable without re-deployment.

The certificates are written to the file config.json.  This file's contents are encrypted with the logon password hash and build in  The password hash is written to the file system as needed.

## As a Desktop or Mobile Application

Determine which desktop to support and make use of the provided tools, in the source code directory, they are:

makeandroid.sh

makeios.sh

makewindows.sh

makelinux.sh

A great deal of setup is required to male these scripts work for android or mac, please refer to the platform documentation for additional setup requirements. Use your go compiler to generate a build on the base platform for Linux's, windows or mac.  Place on your server, USB or shared storage for deployment.

## Setup a NATS Server

This can be a public or private server.  The only difference is if the server is exposed to the public internet.  In our example, the server is public and accessed through DNS. We have multiple Ethernet connections, one is only on the private network, and the other is exposed to the public.  This setups a single node of NATS, multiple nodes are very easy to setup once a single node is working.

First Ethernet - exposes server to a private network.

Second Ethernet exposes server to public network.

Third network is localhost.

These networks define how the server talks to clients.

