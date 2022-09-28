Run Core
   ```shell
   $ cd IoTSDGw_orchestrator/orchestrators/non-3GPP_Access_Only
   $ sudo docker-compose up -d
   ```
![5G Core up](https://github.com/my5G/IoTSDGw_orchestrator/blob/atualizacao-core/doc/img/core-up.png)

Check NFs
   ```shell
   $ cd IoTSDGw_orchestrator/orchestrators/non-3GPP_Access_Only
   $ sudo docker-compose ps
   ```
![5G Core ps](https://github.com/my5G/IoTSDGw_orchestrator/blob/atualizacao-core/doc/img/core-ps.png)
   ```shell
   $ sudo docker-compose logs free5gc-upf
   ```
![5G Core upf running](https://github.com/my5G/IoTSDGw_orchestrator/blob/atualizacao-core/doc/img/core-upf-running.png)