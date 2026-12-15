# Go 1.26 for Mavericks

Go toolchain for Mac OS X 10.9 Mavericks.

## Compiling

### Directly on Mavericks

Install clang22 and ca-certs first.

```sh
sudo installer -pkg golang-<version>-native-mavericks*.pkg -target /
```

In a new Terminal:

```sh
go-126 build -o hello hello.go
./hello
```

### From Apple Silicon

Install clang22 and ca-certs first.

```sh
sudo installer -pkg golang-<version>-cross-mavericks*.pkg -target /
```

In a new Terminal:

```sh
GOARCH=amd64 go-126 build -o hello hello.go
scp hello your-mavericks-system:
```
