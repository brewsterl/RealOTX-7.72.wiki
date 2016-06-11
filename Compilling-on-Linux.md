# How to Compile on Linux:

A detailed and always up-to-date tutorial may be found here:
Download required packages
Launch a terminal, and paste in the following commands:
       
    apt-get install update
    apt-get install git subversion autoconf build-essential pkg-config libboost-dev libgmp3-dev libxml2-dev liblua5.1-0-dev libmysqlclient-dev ccache libboost-filesystem-dev libboost-regex-dev libboost-system-dev libboost-thread-dev screen libssl-dev```

Compiling
Download sources - Launch a terminal, and paste in this command:
           
    git clone https://github.com/brewsterl/RealOTX-7.72.git

Launch a terminal, and type this:
Into Folder run:

     sh ./autogen.sh && ./configure --enable-server-diag --enable-mysql --enable-groundcache --enable-root-permission && make -j 2
