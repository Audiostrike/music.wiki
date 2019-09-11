1. Setup bitcoind on a VM, e.g. with Pierre Rochard's node launcher.
1. Provision a VM with OS: Debian stretch 9.2.1, ram: 3072, disk: 30 GiB
1. Install git. `sudo apt install git-all`
1. Install make and other build essentials. `sudo apt install build-essential`
1. Install go. https://golang.org/doc/install
1. Install tor. Follow instructions on https://torproject.org for tor v3 on debian, including adding apt-transport-https and torproject signing key.
1. Install lnd. https://github.com/lightningnetwork/lnd/blob/master/docs/INSTALL.md
1. Configure lnd to use tor. https://wiki.ion.radar.tech/tutorials/nodes/tor
1. (This step and the subsequent 2 are only temporarily relevant. They are being deprecated by PR https://github.com/Audiostrike/music/pull/10 which moves storage from a database to the file system. This and the next step should be used only until that branch is merged.) Install mariadb. `sudo apt install mariadb-server`
1. Configure database. `sudo mysql -u root` `create database audiostrike;` `grant all privileges on music.* to audiostrike@'%' identified by 'CHANGE_THIS_TO_YOUR_SECRET_DB_PASSWORD'` `grant all privileges on music.* to audiostrike@'localhost' identified by 'CHANGE_THIS_TO_YOUR_SECRET_DB_PASSWORD'`
1. Get mysql for go. `go get github.com/go-sql-driver/mysql`
1. Get gorilla/mux for go. `get github.com/gorilla/mux`
1. Get id3-go. `go get github.com/mikkyang/id3-go`
1. Install protoc.
1. Install protoc-gen-go. `go get -a github.com/golang/protobuf/protoc-gen-go`
1. Install libasound2. `sudo apt install libasound2-dev`
1. Install pkg-config. `sudo apt install pkg-config`
1. Get hajimehoshi/go-mp3. `go get github.com/hajimehoshi/go-mp3`
1. Get hajimehoshi/oto. `go get github.com/hajimehoshi/oto`
1. Get pkg/errors. `go get github.com/pkg/errors`
1. Get faiface/beep. `go get github.com/faiface/beep`
1. Get austk. `go get github.com/audiostrike/music`
1. Build the protobufs. `cd github.com/audiostrike/music && protoc --go_out=plugins=grpc:. pkg/art/art.proto && go build cmd/austk/austk.go`
1. Initialize the austk database and add an mp3 that you the artist created and own. `./austk -dbinit -dbuser audiostrike -dbpass "..." -tlscert ~/.lnd/tls.cert -add some-tagged.mp3 -play`
