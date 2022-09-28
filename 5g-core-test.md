Run Core
   ```shell
   $ cd IoTSDGw_orchestrator/orchestrators/non-3GPP_Access_Only
   $ sudo docker-compose up -d
   ```
![5G Core up](doc/img/core-up.png)

Check NFs
   ```shell
   $ cd IoTSDGw_orchestrator/orchestrators/non-3GPP_Access_Only
   $ sudo docker-compose ps
   ```
![5G Core ps](doc/img/core-ps.png)
   ```shell
   $ sudo docker-compose logs free5gc-upf
   ```
![5G Core upf running](doc/img/core-upf-running.png)