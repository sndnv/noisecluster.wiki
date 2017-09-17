1. Get [scripts](https://github.com/sndnv/noisecluster/tree/master/ve/scripts)

2. Add the following service ```/usr/lib/systemd/system/ve.service```:

```
[Unit]
Description=Noisecluster Ve service
[Service]
ExecStart=/opt/ve/ve_start.sh
ExecStop=/opt/ve/ve_stop.sh
User=ve
Type=simple
RemainAfterExit=yes
[Install]
WantedBy=multi-user.target
```

