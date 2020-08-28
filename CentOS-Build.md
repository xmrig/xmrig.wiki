**:warning: Recent version of this page https://xmrig.com/docs/miner/build/centos7.**

<details>
<summary>Old page</summary>

## CentOS 7

Thanks [Maxim-Mazurok](https://github.com/xmrig/xmrig/issues/326) for these instructions

```bash
sudo yum install -y epel-release
sudo yum install -y git make cmake gcc gcc-c++ libstdc++-static libuv-static hwloc-devel openssl-devel
git clone https://github.com/xmrig/xmrig.git
cd xmrig && mkdir build && cd build
cmake .. -DUV_LIBRARY=/usr/lib64/libuv.a
make
```

</details>