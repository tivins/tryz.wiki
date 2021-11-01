
### Requirements

Install packages 
```sh
apt install libxml2-dev libssl-dev liblzma-dev libboost-all-dev libcurlpp-dev libopenal-dev \
    liblua5.1-0-dev libvorbis-dev libmysql++-dev libluabind-dev libavcodec-dev libavformat-dev\
    libavdevice-dev libswscale-dev libpostproc-dev liblua-dev libluabind-dev
```

Compile
```sh
cd docky
shard-data/build.sh --client
```