# Installation
## Install the dependency
```
sudo apt-get update && sudo apt install -y libprotobuf-dev libprotobuf-c-dev protobuf-c-compiler \
protobuf-compiler python3-protobuf libbsd-dev libcap-dev libnet1-dev libnl-3-dev pkg-config
```
## Build CRIU-RTX

```
git clone https://github.com/ssrg-vt/CRIU-RTX
cd CRIU-RTX
```
On the server node:
```
git checkout dsm_server_n_nodes
make
```
On the client node:
```
git checkout dsm_client
make -C criu-3.15/
```