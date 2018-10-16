# OpenStack Triage Tips

## Get the versions of OpenStack and Drivers

```bash
$ find . -name "*" -type f | xargs grep -n -P -i "starting.*" | grep -v "eventlet"

/var/log/cinder/scheduler.log:4490:2018-03-03 00:13:06.689 3581 INFO cinder.service [-] Starting cinder-scheduler node (version 9.1.4)
/var/log/cinder/scheduler.log:8000:2018-09-06 21:04:58.062 974844 INFO cinder.service [-] Starting cinder-scheduler node (version 9.1.4)

/var/log/cinder/volume.log:25398:2018-09-06 21:03:36.372 969733 INFO cinder.service [-] Starting cinder-volume node (version 9.1.4)
/var/log/cinder/volume.log:25434:2018-09-06 21:03:36.406 969733 INFO cinder.volume.manager [req-2122ed0d-c21c-46f1-b104-db9ea0c7934e - - - - -] Starting volume driver EMCVNXDriver (08.00.00)
```