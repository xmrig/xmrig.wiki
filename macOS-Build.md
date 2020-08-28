**:warning: Recent version of this page https://xmrig.com/docs/miner/macos-build.**

<details>
<summary>Old page</summary>

## macOS

You need [Homebrew](https://brew.sh/) installed.
```
brew install cmake libuv libmicrohttpd openssl hwloc
git clone https://github.com/xmrig/xmrig.git
cd xmrig
mkdir build
cd build
cmake .. -DOPENSSL_ROOT_DIR=/usr/local/opt/openssl
make
```

</details>