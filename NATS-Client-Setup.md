To obtain a high level of privacy it is recommended that the client be recompiled using your encryption keys created during NATS Server Setup.

# Create Environment

    mkdir /home/MYUSER/go
    cd go
    mkdir src
    cd src
    mkdir github.com
    mkdir MYPROJECTNAME
    cd MYPROJECTNAME
    git clone https://github.com/nh3000-org/nh3000.git



We use the go language for our base language.  Follow go installation instructions for your platform here. It is possible that this will be done once for the server (If you are compiling the NATS server) and once for the client that will compile the NH3000 binaries or other needed binaries.

[GO LANGUAGE INSTALL](https://go.dev/doc/install)

Test your go installation by executing `go version`




### Take note that the pem's need to have exact line endings as "\n".  This applies to its use in a go program.