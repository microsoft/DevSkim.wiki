Latest version of DevSkim CLI can be downloaded from [Release Section](https://github.com/Microsoft/DevSkim/releases)
Installation steps are different for each operating system.

# Windows (x64)

DevSkim is available for 64-bit version of Windows only and is distributed as a zip archive

## ZIP Archive

Extract files from ZIP archive by opening the archive in file explorer and copying files to destination folder.

# Linux

## Ubuntu / Debian

Install DevSkim on Debian/Ubuntu based distributions using `apt` or `dpkg`.

```console
# Download the .deb file from Github
linux$ wget https://github.com/Microsoft/DevSkim/releases/download/X.Y.Z/devskim-X.Y.Z_amd64.deb

# Install it
linux$ dpkg -i devskim-0.1.5_amd64.deb

# Finish installing dependencies
linux$ sudo apt-get install -f

```