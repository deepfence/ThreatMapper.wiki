# Deepfence Management Console - Additional Installation notes

## First-time Use

Once the Console is installed, the first step is to register a user.

If the Management Console has been installed on a system with IP address x.x.x.x, fire up a browser and navigate to https://x.x.x.x/.  Register the first admin user.

Once the first admin user has been registered, it's not possible to register further users in this way.  They must be invited by an admin user on the running system.

## Obtaining the Deepfence API Key

You will need an API key when you deploy sensor agents, or when you need to use the Deepfence API.

Go to `Settings` -> `User Management` and make note of the API key; you will need it when deploying the Deepfence sensors.

## Using your own TLS certificates

Custom TLS certificates may be used for the web front-end hosted on the console machine. 

On the console machine, place the certificate and private key in `/etc/deepfence/certs` folder. Deepfence looks for the file with `.key` and `.crt` extensions on the specified location on the host:

```shell script 
  # Provide the SSL key and cert, for example, using OpenSSL to create a self-signed pair
  sudo openssl req -x509 -newkey rsa:4096 \
      -keyout /etc/deepfence/certs/sslkey.key -out /etc/deepfence/certs/sslcert.crt \
      -days 365 -nodes

  # restart the management console to use the new TLS certificate
  docker-compose -f docker-compose.yml down
  docker-compose -f docker-compose.yml up -d
```