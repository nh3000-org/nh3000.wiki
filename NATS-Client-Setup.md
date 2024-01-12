To obtain a high level of privacy it is recommended that the client be recompiled using your encryption keys created during NATS Server Setup.

We use the go language for our base language.  Follow go installation instructions for your platform here. It is possible that this will be done once for the server (If you are compiling the NATS server) and once for the client that will compile the NH3000 binaries or other needed binaries.

[GO LANGUAGE INSTALL](https://go.dev/doc/install)

Test your go installation by executing `go version`


  
# Create Environment

Create a project file to hold the  [NH3000 Source Code](https://github.com/nh3000-org/nh3000)

    mkdir /home/MYUSER/go
    cd go
    mkdir src
    cd src
    mkdir github.com
    git clone https://github.com/nh3000-org/nh3000.git

A project nh3000 is created in your source code directory for github.

    cd nh3000

Setup dependencies

    go mod init
    go mod tidy

Edit nhauth.go

cd nhauth
code nhauth.go

Examine these values very carefully, change them as per your NATS Server Setup.  Use the encryption certificates and user.

### Take note that the pem's need to have exact line endings as "\n".  This applies to its use in a go program.

We use the cmd pattern for go developemnt.

    cd cmd

There are 3 directories here for the functions this source code provides, they are:

* file - File Encrypter/Decrypter
* gui - Windows, Linux Mac, Android and IOS User Interface
* log - Log file examiner for monitoring log files



# Run the gui

cd gui

go run nhgui.go

# Logon

![Logon](https://github.com/nh3000-org/nh3000/blob/main/WepPage/1.png)

This screen provides the gateway to unlocking local file encryption, which means that the configuration parameters are encrypted on the client.  The default password is: 123456.  This should be changed upon the first use.  Change the password on the Password Reset panel.

Once you have Tried the Password, the configuration parameters are loaded and these functions are unlocked:

* Alias - name used to identify posts
* URL = address of nats server IP or DNS
* Queue - message Queue used by compartment
* Queue Password - password used by compartment
* Logon - accept these settings and start thread to read Queue, post welcome
* Security Erase - erase persistence on server and setup using Settings panel

Logon to start the message thread and save on screen settings.

# Change the Password

![Password Reset](https://github.com/nh3000-org/nh3000/blob/main/WepPage/4.png)

* Original Password - password used to log on

Try Password

* New Password
* New Password Again

Change Password

Once this is complete. Signoff/Signon.

# Messages

![Password Reset](https://github.com/nh3000-org/nh3000/blob/main/WepPage/7.png)

Send a message:

* Message for Encryption

Send

Receive messages:

Left panel for message headers.

Right panel for messages.

Click on header to display message details.  There is identifying detail encoded in the message which can be used for authenticate for the validity of the message.

Copy to Clipboard

Use this to copy this text to the clipboard to include in other applications such as ticketing.

# Enc/Dec


![Password Reset](https://github.com/nh3000-org/nh3000/blob/main/WepPage/8.png)

* 24 Character Password
* Input
* Output

Decrypt Message

Encrypt Message

* Output

Copy to Clipboard

Test, test and test. 










