### First git clone and checkout database YARR SW
```
git clone https://github.com/jlab-hep/Yarr.git
cd Yarr
git checkout database
```

### Load mongocxx and boost libraries
`source /opt/rh/rh-mongodb36/enable`

### Use Makefile to compile
```
ch src
make -j4
```

In [database branch](https://github.com/jlab-hep/Yarr), we added boost and mongocxx-v3's header files path and libraries path.

* Header files path

[Makefile l.38](https://github.com/jlab-hep/Yarr/blob/6dcbb3b362369a42cd13a47ea06c8b0ccff792d3/src/Makefile#L38)
`CPPFLAGS += -I/opt/rh/rh-mongodb36/root/usr/include/mongocxx/v_noabi -I/opt/rh/rh-mongodb36/root/usr/include/bsoncxx/v_noabi`

* Libraries path

[Makefile l.39](https://github.com/jlab-hep/Yarr/blob/6dcbb3b362369a42cd13a47ea06c8b0ccff792d3/src/Makefile#L39)
`LDFLAGS += -L/opt/rh/rh-mongodb36/root/usr/lib64 -lmongocxx -lbsoncxx`