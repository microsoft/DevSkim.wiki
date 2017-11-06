You can install DevSkim on Debian/Ubuntu distributions using `apt` or `dpkg`.

### Installation

```
# Install dependency
sudo apt-get install libunwind8

# Download the .deb file from Github
wget https://github.com/Microsoft/DevSkim/releases/download/0.1.5/devskim-0.1.5_amd64.deb

# Install it
dpkg -i devskim-0.1.5_amd64.deb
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