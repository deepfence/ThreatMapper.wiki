## Prerequisites

Build host:
 * 16 Gb RAM, 4 cores to build and run the Deepfence Management Console
 * Packages: build tools, golang, docker, docker-compose
   * Ubuntu/Debian: `apt install build-essential golang-go docker.io docker-compose`

If necessary, enable docker for the user account that will build the Deepfence containers:

```shell script
sudo usermod -aG docker $USER # start new shell, or 'su $USER' for group change to take effect
```

## Building the Container Images

```shell script
git clone https://github.com/deepfence/ThreatMapper.git
cd ThreatMapper
./build.sh
```

The build process will create a number of container images and store these in your local Docker repository.

## Installing and Running the Management Console

### Running the Deepfence Management Console on the local machine

```shell script
cd ThreatMapper/deployment-scripts
docker-compose -f docker-compose.yml up --detach
```

Once started, you can point a web browser at `https://--IP-ADDRESS---/` to register a first user on the Deepfence Management Console.  See [Initial Configuration](Console-Initial-Configuration) for more information.

To stop the Deepfence Management Console:

```shell script
docker-compose -f docker-compose.yml down
```


