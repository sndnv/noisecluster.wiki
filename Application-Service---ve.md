1. Create run script ```/home/<service user>/ve/run.sh```
```bash
#!/bin/bash

cd /home/<service user>/ve
/usr/bin/java -cp ./conf/:ve-assembly-1.0.0.jar ve.Main
```

2. Add the following service ```/usr/lib/systemd/system/ve.service```:

```
[Unit]
Description=Noisecluster Ve service
[Service]
ExecStart=/home/<service user>/ve/run.sh
User=<service user>
Type=simple
[Install]
WantedBy=multi-user.target
```

