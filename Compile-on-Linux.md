
### Requirements

Install packages 
```sh
apt install \
    cmake build-essential \
    libxml2-dev \
    libssl-dev liblzma-dev libboost-all-dev libcurlpp-dev \
    libgif-dev libjpeg-dev \
    libogg-dev libvorbis-dev libopenal-dev \
    libmysqlclient-dev \
    libavcodec-dev libavformat-dev libavdevice-dev \
    libswscale-dev libpostproc-dev \
    liblua5.1-dev libluabind-dev
```

git clone --depth 1 git@github.com:ryzom/ryzomcore.git
cd ryzomcore.git


### Compile

```sh
cd docky
shard-data/build.sh --client
```
This will create the source in `shard-data/src/build-client-static`.

NB: To rebuild all :

```sh
rm -rf shard-data/src/build-client-static
shard-data/build.sh --client
```

### Fix versions conflicts

* `luabind::detail::push` (‘push’ is not a member of ‘luabind::detail’)
* in `ryzom-core.git/code/nel/src/misc/system_info.cpp`
  ```cpp
  // #include <sys/sysctl.h>
  #include <linux/sysctl.h>
  ```

build

```sh
git clone git@github.com:ryzom/ryzomcore.git
cd ryzomcode
rm CMakefile.cache
mkdir cmake && cd cmake
cmake ..
```