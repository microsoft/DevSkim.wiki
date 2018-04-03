Latest version of DevSkim CLI can be downloaded from [Release Section](https://github.com/Microsoft/DevSkim/releases).
Installation steps differ for each operating system.

# Windows (x64)

DevSkim is available for 64-bit version of Windows only and is distributed as a zip archive

## ZIP Archive

Extract files from ZIP archive by opening the archive in file explorer and copying files to destination folder.

# Linux

## Ubuntu (xenial)

Add repository and key with the following script:

```console
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod xenial main" > /etc/apt/sources.list.d/microsoft.list'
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
wget https://github.com/Microsoft/DevSkim/releases/download/X.Y.Z/devskim-X.Y.Z_amd64.deb

# Install it
dpkg -i devskim-X.Y.Z_amd64.deb

# Finish installing dependencies
sudo apt-get install -f

```