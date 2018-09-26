# Debian/Ubuntu from packagecloud.io

We publish `apt-get install`able .debs on packagecloud.io.

**Warning: `curl`ing to `bash` has all the usual caveats.** [packagecloud has more detailed instructions.](https://packagecloud.io/segment/chamber/install#bash-deb)

```
curl -s https://packagecloud.io/install/repositories/segment/chamber/script.deb.sh | sudo bash
apt-get install -y chamber
```

# Fedora from packagecloud.io

We publish `yum install`able .rpms on packagecloud.io.

**Warning: `curl`ing to `bash` has all the usual caveats.** [packagecloud has more detailed instructions.](https://packagecloud.io/segment/chamber/install#bash-rpm)

```
curl -s https://packagecloud.io/install/repositories/segment/chamber/script.rpm.sh | sudo bash
yum install -y chamber
```

# Linux binaries

[Our Github release page](https://github.com/segmentio/chamber/releases) has binaries.

```
curl -LOs https://github.com/segmentio/chamber/releases/download/${version}/chamber-${version}-linux-amd64
```

# macOS binaries

[Our Github release page](https://github.com/segmentio/chamber/releases) has binaries.

```
curl -LOs https://github.com/segmentio/chamber/releases/download/${version}/chamber-${version}-darwin-amd64
```

# Advanced: `go get`

If you have a reasonable `go` development environment set up, you should be able to install using `go get -u github.com/segmentio/chamber`. We support `go get` on all currently stable releases of Go.
