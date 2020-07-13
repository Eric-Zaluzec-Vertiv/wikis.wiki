## Tested two methods
- Using docker's journald driver, where Systemd journald is running inside container. The service running inside container output logs to stdout.

- Mounting host's journald socket to container, where Systemd journald is not running inside container. The service running inside container output logs using python-systemd.

### 1. Using docker's journald driver.

- Set journald driver in docker-compose file or in docker run command line:
```version: '3.7'
services:
  sip:
    image: docker.pkg.github.com/vertiv-it-systems/sip-docker/sip-docker:latest
    secrets:                   
     - sip_secret
    command: ["/usr/bin/start.sh"]
    networks:
      hostnet: {}
    logging:
      driver: "journald"
    deploy:
      replicas: 1
      update_config:
        parallelism: 1
        delay: 5s
        failure_action: continue
        monitor: 5s
        max_failure_ratio: 0.0
        order: start-first
secrets:                       
  sip_secret:
    external: true
networks:
  hostnet:
    external: true
    name: host
```

```
docker run --network host --log-driver=journald --privileged d45ff6f963fb8bc1950beb2567d59a1b6ed4627a8ede4a627a57844b4fef4783
```

- Log outputs can be found running `journalctl -o json-pretty CONTAINER_NAME=<name>`
```
root@RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE:~# journalctl CONTAINER_NAME=sip_sip.1.177tsfcty52icanro3ax8edr5
-- Logs begin at Thu 2020-07-09 18:11:37 UTC, end at Mon 2020-07-13 16:53:27 UTC. --
Jul 13 16:53:17 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE 906e499fdd12[1038]: [DEBUG app_sip_combined.py:33 main] Options {'ws_host': 'localhost', 'ws_port': '9000', 'debug_wss': 'False', 'postgres_connection': '', 'log
ging_level': 'DEBUG'}
Jul 13 16:53:17 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE 906e499fdd12[1038]: [DEBUG selector_events.py:53 __init__] Using selector: EpollSelector


root@RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE:~# journalctl -o json-pretty CONTAINER_NAME=sip_sip.1.177tsfcty52icanro3ax8edr5
{
        "__CURSOR" : "s=6fc48607483b416eabc387a679a2bc53;i=6ff698;b=ac4cfb77a5784111b55fe51917665dc8;m=1240f443302;t=5aa5587020df7;x=4664ae30b512af9d",
        "__REALTIME_TIMESTAMP" : "1594659197554167",
        "__MONOTONIC_TIMESTAMP" : "1254386578178",
        "_BOOT_ID" : "ac4cfb77a5784111b55fe51917665dc8",
        "PRIORITY" : "6",
        "_UID" : "0",
        "_GID" : "0",
        "_CAP_EFFECTIVE" : "3fffffffff",
        "_SYSTEMD_SLICE" : "system.slice",
        "_MACHINE_ID" : "bba30079790614d191de00e0862d2afe",
        "_HOSTNAME" : "RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE",
        "_PID" : "1038",
        "_COMM" : "dockerd",
        "_EXE" : "/usr/bin/dockerd",
        "_CMDLINE" : "/usr/bin/dockerd -H fd://",
        "_SYSTEMD_CGROUP" : "/system.slice/docker.service",
        "_SYSTEMD_UNIT" : "docker.service",
        "_SYSTEMD_INVOCATION_ID" : "f4fb9f1e99a446c89a5518e2fae07fb6",
        "_TRANSPORT" : "journal",
        "MESSAGE" : "[DEBUG app_sip_combined.py:33 main] Options {'ws_host': 'localhost', 'ws_port': '9000', 'debug_wss': 'False', 'postgres_connection': '', 'logging_level': 'DEBUG'}",
        "IMAGE_NAME" : "docker.pkg.github.com/vertiv-it-systems/sip-docker/sip-docker:latest",
        "SYSLOG_IDENTIFIER" : "906e499fdd12",
        "CONTAINER_ID" : "906e499fdd12",
        "CONTAINER_ID_FULL" : "906e499fdd12aeafce008e80c6f9b094eb805d7509661d803cac0682389ef312",
        "CONTAINER_NAME" : "sip_sip.1.177tsfcty52icanro3ax8edr5",
        "CONTAINER_TAG" : "906e499fdd12",
        "_SOURCE_REALTIME_TIMESTAMP" : "1594659197554125"
}
{
        "__CURSOR" : "s=6fc48607483b416eabc387a679a2bc53;i=6ff699;b=ac4cfb77a5784111b55fe51917665dc8;m=1240f4481a7;t=5aa5587025caa;x=2244ea604b8a0f85",
        "__REALTIME_TIMESTAMP" : "1594659197574314",
        "__MONOTONIC_TIMESTAMP" : "1254386598311",
        "_BOOT_ID" : "ac4cfb77a5784111b55fe51917665dc8",
        "PRIORITY" : "6",
        "_UID" : "0",
        "_GID" : "0",
        "_CAP_EFFECTIVE" : "3fffffffff",
        "_SYSTEMD_SLICE" : "system.slice",
        "_MACHINE_ID" : "bba30079790614d191de00e0862d2afe",
        "_HOSTNAME" : "RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE",
        "_PID" : "1038",
        "_COMM" : "dockerd",
        "_EXE" : "/usr/bin/dockerd",
        "_CMDLINE" : "/usr/bin/dockerd -H fd://",
        "_SYSTEMD_CGROUP" : "/system.slice/docker.service",
        "_SYSTEMD_UNIT" : "docker.service",
        "_SYSTEMD_INVOCATION_ID" : "f4fb9f1e99a446c89a5518e2fae07fb6",
        "_TRANSPORT" : "journal",
        "IMAGE_NAME" : "docker.pkg.github.com/vertiv-it-systems/sip-docker/sip-docker:latest",
        "MESSAGE" : "[DEBUG selector_events.py:53 __init__] Using selector: EpollSelector",
        "SYSLOG_IDENTIFIER" : "906e499fdd12",
        "CONTAINER_ID" : "906e499fdd12",
        "CONTAINER_ID_FULL" : "906e499fdd12aeafce008e80c6f9b094eb805d7509661d803cac0682389ef312",
        "CONTAINER_NAME" : "sip_sip.1.177tsfcty52icanro3ax8edr5",
        "CONTAINER_TAG" : "906e499fdd12",
        "_SOURCE_REALTIME_TIMESTAMP" : "1594659197574260"
}
```

### 2. Mounting host's journald socket to container.

- Create volume mount to journald socker in docker run command line:
```
docker run --network host -v /dev/log:/dev/log -v /var/run/systemd/journal/socket:/var/run/systemd/journal/socket --privileged d45ff6f963fb8bc1950beb2567d59a1b6ed4627a8ede4a627a57844b4fef4783
```

- Log output can be found running `journalctl -f`
```
Jul 09 19:27:21 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE __main__[30060]: Hello everyone!
Jul 09 19:27:21 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE __main__[30060]: Hows debugging?
Jul 09 19:27:21 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE __main__[30060]: Trying to do something
Jul 09 19:27:21 RDU301-BBA30079-7906-14D1-91DE-00E0862D2AFE __main__[30060]: Test Exception
                                                                             Traceback (most recent call last):
                                                                               File "test.py", line 10, in <module>
                                                                                 raise Exception('foo')
```
                                                                             Exception: foo

## Notes
- Using docker journald driver allows you to show only logs for a specific container & grep to filter those logs based on what you are looking for.

- Mounting host journald socket doesn't allow you to show only the logs for a specific container. You have to parse entire journald logs.