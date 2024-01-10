# Create Environment

We use the go language for our base language.  Follow go installation instructions for your platform here. It is possible that this will be done once for the server (If you are compiling the NATS server) and once for the client that will compile the NH3000 binaries.

[GO LANGUAGE INSTALL](https://go.dev/doc/install)

Test your go installation by executing `go version`


# Setup Directories

## /opt/nats

Top directory to hold the binaries, configurations and startup scripts.

## /opt/nats/bin

Directory to nats-server binary.

## /opt/nats/jetstream

Directory to hold persistence objects.

## /opt/nats/ssl

Directory for SSL certificate generation and storage.

# Get NATS Binaries

Choose to either download or build the binaries.  



