### Install prerequisites from [here.](https://github.com/my5G/IOTSDGW_ORQUESTRATOR/wiki/Install-prerequisites): ###
### Install Kernel support ###
Install User Plane Function (UPF)
As noted above, the GTP kernel module used by the UPF requires that you use Linux kernel version 5.0.0-23-generic, 5.4.x, or newer. To verify your version:
```shell
$ uname -r
```
Retrieve the 5G GTP-U kernel module using git and build it
```shell
git clone https://github.com/free5gc/gtp5g.git
cd gtp5g
make
sudo make install
```
### Install 5G Core ###
* Install from source: [free5gc](https://www.free5gc.org/installations/stage-3/): 
* Install from Docker:
```bash
$ cd IoTSDGw-orchestrator
$ git checkout atualizacao-core
$ sudo make base
```
### Install my5G - non3GPP access ###
```shell
$ cd IoTSDGw-orchestrator
$ sudo make non3gpp
```
