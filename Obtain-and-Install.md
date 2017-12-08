Latest version of DevSkim CLI can be downloaded from [Release Section](https://github.com/Microsoft/DevSkim/releases)
Installation steps are different for each operating system.

# Windows (x64)

DevSkim is available for 64-bit version of Windows only and is distributed as a zip archive and MSI

## ZIP Archive

Extract files from ZIP archive by opening the archive in file explorer and copying files to destination folder.

# Linux

## Ubuntu / Debian

Install DevSkim on Debian/Ubuntu based distributions using `apt` or `dpkg`.

```
# Download the .deb file from Github
wget https://github.com/Microsoft/DevSkim/releases/download/X.Y.Z/devskim-X.Y.Z_amd64.deb

# Install it
dpkg -i devskim-0.1.5_amd64.deb

# Finish installing dependencies
sudo apt-get install -f

```

### Running DevSkim

```
devskim analyze PATH
```

### Example

```
# mkdir test
# echo "var x = MD5();" > test/md5-test.js
# devskim analyze test
file:test/md5.js
        line:1,8 - DS126858 [Critical] - Weak/Broken Hash Algorithm

Issues found: 1 in 1 files
Files analyzed: 1
Files skipped: 0
```