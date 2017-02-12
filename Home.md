#Welcome to the streammail wiki!

## Hints on getting things working:

### installing/compiling stream.go
A. get dependencies

* go get github.com/btcsuite/btcutil/base58
* go get github.com/julienschmidt/httprouter
* go get github.com/urfave/negroni

B. Depending on your environment, you may also need to do this (or some variation):

* mkdir bin
* export GOBIN=$PWD/bin

C. install the Stream server (for storage)

* go install stream.go

D. run it (server listens on port 8080)

* bin/stream -tls=false

E. see if index page is reachable

* Welcome! should be returned


