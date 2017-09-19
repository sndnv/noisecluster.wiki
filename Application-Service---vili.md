The scripts for controlling ``vili``'s lifecycle can be found [here](https://github.com/sndnv/noisecluster/tree/master/vili/scripts).

## Running as a Windows service
According to the [WASAPI MSDN page](https://msdn.microsoft.com/en-us/library/windows/desktop/dd316551(v=vs.85).aspx), it should be possible to have ``vili`` run as a service and capture audio.

Neither ``vili`` nor the scripts support native Windows services, so [this](https://stackoverflow.com/questions/415409/run-batch-file-as-a-windows-service) stackoverflow page could be a good place to start.

## Running at user login/logout via the Task Scheduler
For more information, check [this](https://superuser.com/questions/15596/automatically-run-a-script-when-i-log-on-to-windows) superuser/stackoverflow page.
