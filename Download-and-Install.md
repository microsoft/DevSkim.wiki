Latest version of DevSkim CLI can be downloaded from [Release Section](https://github.com/Microsoft/DevSkim/releases).
Installation steps differ for each operating system.

# Windows (x64)

DevSkim is available for 64-bit version of Windows only and is distributed as a zip archive

## ZIP Archive

Extract files from ZIP archive by opening the archive in file explorer and copying files to destination folder.

# OS X (x64)

DevSkim is available for 64-bit version of OS X only and is distributed as a zip archive

## ZIP Archive

Extract files from ZIP archive by opening the archive in finder and copying files to destination folder.

# Linux

## Ubuntu / Debian

Add repository and key with the following script:

### Ubuntu 16.04 (Xenial)

```console
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod xenial main" > /etc/apt/sources.list.d/microsoft.list'
```

### Ubuntu 14.04 (Trusty)

```console
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod trusty main" > /etc/apt/sources.list.d/microsoft.list'
```

### Debian 9 (Stretch)

```console
sudo apt-get install curl apt-transport-https
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-debian-stretch-prod stretch main" > /etc/apt/sources.list.d/microsoft.list'
```

### Debian 8 (Jessie)

```console
sudo apt-get install curl apt-transport-https
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-debian-jessie-prod jessie main" > /etc/apt/sources.list.d/microsoft.list'
```

Then update the package cache and install the package using:

```console
sudo apt-get update
sudo apt-get install devskim
```


## Debian-based distributions

Install DevSkim on Debian based distributions using `apt` or `dpkg`.

```console
# Download the .deb file from Github
wget https://github.com/Microsoft/DevSkim/releases/download/0.1.9/devskim-0.1.9_amd64.deb

# Install it
dpkg -i devskim-0.1.9_amd64.deb

# Finish installing dependencies
sudo apt-get install -f
```