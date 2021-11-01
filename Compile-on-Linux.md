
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

### Build Client

```sh
git clone --depth 1 git@github.com:ryzom/ryzomcore.git
cd ryzomcode
rm CMakeCache.txt
mkdir cmake && cd cmake
cmake ..
```