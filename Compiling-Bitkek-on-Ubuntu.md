Run these terminal commands:

`sudo apt-get update`

`sudo apt-get install software-properties-common`

`sudo add-apt-repository ppa:bitcoin-unlimited/bu-ppa`

`sudo apt-get install git build-essential libtool autotools-dev automake pkg-config`

`sudo apt-get install libssl-dev libevent-dev bsdmainutils libboost-all-dev`

`sudo apt-get install libqt4-dev libprotobuf-dev protobuf-compiler libqrencode`

`sudo apt-get install software-properties-common`

`sudo add-apt-repository ppa:bitcoin-unlimited/bu-ppa`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

`mkdir -p ~/src`

`git clone https://github.com/Bitkek/Bitkek Bitkek`

`cd Bitkek`

`git checkout release`

`./autogen-sh`

`./configure --with-qt`

`make`
`sudo make install`
