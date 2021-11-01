
### Requirements

Install packages 
```sh
apt install libxml2-dev libssl-dev liblzma-dev libboost-all-dev libcurlpp-dev libopenal-dev \
    liblua5.1-0-dev libvorbis-dev libmysql++-dev libluabind-dev libavcodec-dev libavformat-dev\
    libavdevice-dev libswscale-dev libpostproc-dev liblua-dev libluabind-dev
```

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

* luabind::detail::push (‘push’ is not a member of ‘luabind::detail’)