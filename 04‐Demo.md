## SeQaM Demo

The platform allows to experiment on how different conditions in the edge environment affect the response time (end to end latency) of a user application.


### 1. An example App

In order to be aware of how environment conditions affect an application latencies, we need to instrument the app using [Open Telemetry](https://opentelemetry.io/).

As an example, let's instrument a real-time video processing app. This app implements one of the autonomous driving tasks recognizing traffic signs. 

The below picture illustrates this application running.


### 2. Instrument the App

The app consist of a client and a server parts.

In the below code snippet you can see a span hierarchy for the client part. The 'e2e-latency' span comprises four sub-spans '1-client-preprocessing', '2-client-send-data', '3-client-receive-data' and '4-client-render-result':

```python
def run_client():
    while True:
        with tracer.start_as_current_span('e2e-latency'):
            tracer_context = get_current_tracer_context()
            with tracer.start_as_current_span('1-client-preprocessing'):
                raw_frame = get_frame_from_camera()
                preprocessed_frame = preprocess_frame(raw_frame)
            with tracer.start_as_current_span('2-client-send-data'):
                response = send_frame_to_server(preprocessed_frame, tracer_context)
            with tracer.start_as_current_span('3-client-receive-data'):
                detected_traffic_signs = get_detected_traffic_signs(response)
            with tracer.start_as_current_span('4-client-render-result'):
                render(raw_frame, detected_traffic_signs)
```

The 'e2e-latency' span lasts the whole time that was required to get a frame from a camera, prepare it for sending over network ('1-client-preprocessing'), the time required to deliver the frame with the tracer context to the server part, and the time to detect the traffic signs by the server part ('2-client-send-data' with additional spans produced by the server within the transferred tracer context), time to deserialize that detected signs by the client part ('3-client-receive-data'), and, finally, time to render the frame with detected traffic signs on the user display ('4-client-render-result').

The server part is implemented as a stateless application that processes incoming HTTP POST requests from clients and instrumented as follows:

```python
@app.post('/detect-traffic-signs')
def detect_traffic_signs(request: Request) -> DetectedTrafficSigns:
    frame: Frame = request.frame
    tracer_context: Context = request.context
    with tracer.start_as_current_span("server-main", context=tracer_context):
        with tracer.start_as_current_span('server-read-data'):
            processed_frame = process_frame(frame)
        with tracer.start_as_current_span('3-server-processing'):
            return infer_traffic_signs(processed_frame)
```

The client part is running all the time until user decides to stop it and continuously asks the server part to process frames from the camera. It produces a big amount of the above named spans with different durations.


### 3. Scenario Config

After you installed our platform with the `api/bin/install.sh` script, you can find a `ScenarioConfig.json` file in the configuration dot-folder `.seqam_fh_dortmund_project_emulate/` under your user home directory. The `ScenarioConfig.json` file describes the device types and names as well as types and ports of the components that they shall run. For example the following file

```json
{
  "distributed": {
    "ue": [
      {
        "name": "client",
        "component_type": "distributed_event_manager",
        "port": 9011
      },
      {
        "name": "load-client",
        "component_type": "network_event_manager",
        "port": 9012
      }
    ],
    "server": [
      {
        "name": "server1",
        "component_type": "distributed_event_manager",
        "port": 9001
      },
      {
        "name": "server2",
        "component_type": "distributed_event_manager",
        "port": 9002
      },
      {
        "name": "load-server",
        "component_type": "network_event_manager",
        "port": 9003
      }
    ],
    "router": [
      {
        "name": "router1",
        "description": "A Cisco router",
        "host": "172.22.228.111",
        "vendor": "cisco",
        "sampling_interval": 1000,
        "emulate": true
      },
      {
        "name": "demo",
        "description": "Another vendor router",
        "host": "10.0.0.1",
        "vendor": "mikrotik",
        "emulate": true
      }
    ]
  }
}
```

states that two user-equipment (ue) devices named "client" and "load-client" shall run "distributed_event_manager" and "network_event_manager" components, respectively; two server devices named "server1", "server2" shall run "distributed_event_manager" component and one server device "load-server" shall run another "network_event_manager" instance; and, finally, there are two router devices "router1" and "demo" that will be observed using the SNMP protocol. The "sampling_interval" parameter specifies the router sampling rate in milliseconds. If no "sampling_interval" provided, then the default of 5000 milliseconds is applied.

The IP addresses of all the devices, except of routers, will be resolved automatically while the components are starting up.

The platform allows us to control all the declared devices and to observe their status using so-called commands.


### 4. Control platform

#### 4.1. Starting the platform and deploying the components

Let's open the `env` file on the configuration dot-folder `~/.seqam_fh_dortmund_project_emulate` and update the `SEQAM_CENTRAL_HOST` variable with the domain name of the machine `Demo-Client`, where we are going to deploy the central component, and update the `MECS_WARE_5G_URL`, `MECS_WARE_5G_LOGIN`, `MECS_WARE_5G_PASSWORD` variables with the 5G controlling software credentials.

Then we build the platform components executing the following command on the platform source-code folder:

```shell
./bare-composes/generate-docker-composes.sh y
```

where the `y` parameter means that we need to build tarballs ready to be copied to the remote devices without requirement to rebuild them again and again on every device.

After execution, the script creates, under the `bare-composes/` folder, the below subfolders:

```text
seqam-central
seqam-distributed-event-manager
seqam-network-event-manager
seqam-net-spy
seqam-docker-compose-tree
```

The `seqam-central` folder, contains the central platform component tarball, docker-compose files, and a copy of the configuration dot-folder `~/.seqam_fh_dortmund_project_emulate`; the `seqam-distributed-event-manager`, `seqam-network-event-manager`, and `seqam-net-spy` contain the components tarballs. Additionally, all these folders contain a little `load-image.sh` script facilitating the deployment of tarballs on docker. 

The `seqam-docker-compose-tree` folder is special, because it reflects the structure of the `ScenarioConfig.json` file and contains the docker compose files for all the declared components:

```text
├── seqam-docker-compose-tree
│   ├── server
│   │   ├── load-server
│   │   │   └── docker-compose.yaml
│   │   ├── server1
│   │   │   └── docker-compose.yaml
│   │   └── server2
│   │       └── docker-compose.yaml
│   └── ue
│       ├── client
│       │   └── docker-compose.yaml
│       └── load-client
│           └── docker-compose.yaml
```

We ensure that some recent Signoz version with the applied `apply-me-on-new-signoz.diff` is running on the machine where we are going to deploy the central component:

```shell
ssh Demo-Client

docker ps --format {{.Names}}
signoz-otel-collector
signoz
signoz-clickhouse
signoz-zookeeper-1
```

We copy the content of the `seqam-central` folder to that machine:

```shell
scp -r seqam-central/ Demo-Client:
```

`ssh` to the machine, deploy the central component tarball and start it:

```shell
cd seqam-central/

./load-image.sh seqam.central.tar.gz

docker compose up -d
```

Now we can point our web browser to http://demo-client:8000/ and see a so-called platform chat window.
We can type "hello" in the prompt and check the response:

```text
SEQAM Chat v0.27.1-20250415 ;)
API docs


4/17/2025, 2:19:55 PM <<< hello
4/17/2025, 2:19:55 PM http://seqam-command-translator:8001/translate/ >>> <Response [200]>
4/17/2025, 2:19:55 PM EventOrchestratorModuleREST >>> Guten Tag!
4/17/2025, 2:19:55 PM http://seqam-event-orchestrator:8002/event/ >>> <Response [200]>


________________________________ Send
```

You can click on [API docs](http://demo-client:8000/docs) link on the upper left corner under the "SEQAM Chat v0.27.1-20250415 ;)" caption. Here you can try to execute the `GET /config/ScenarioConfig.json` API call. It shall output you something like the following:

```json
{
  "distributed": {
    "ue": [
      {
        "name": "client",
        "component_type": "distributed_event_manager",
        "port": 9011
      },
      {
        "name": "load-client",
        "component_type": "network_event_manager",
        "port": 9012
      }
    ],
    "server": [
      {
        "name": "server1",
        "component_type": "distributed_event_manager",
        "port": 9001
      },
      {
        "name": "server2",
        "component_type": "distributed_event_manager",
        "port": 9002
      },
      {
        "name": "load-server",
        "component_type": "network_event_manager",
        "port": 9003
      }
    ],
    "router": [
      {
        "name": "router1",
        "description": "A Cisco router",
        "host": "172.22.228.111",
        "vendor": "cisco",
        "sampling_interval": 1000,
        "emulate": true,
        "interface_oids": {
          "bytes_recv": "1.3.6.1.2.1.2.2.1.10.",
          "bytes_sent": "1.3.6.1.2.1.2.2.1.16.",
          "bandwidth": "1.3.6.1.2.1.2.2.1.5.",
          "packets_recv": "1.3.6.1.2.1.2.2.1.11.",
          "packets_sent": "1.3.6.1.2.1.2.2.1.17."
        },
        "extends": "common",
        "cpus_oid": "1.3.6.1.4.1.9.9.109.1.1.1.1.5",
        "memory_oids": {
          "available": "1.3.6.1.4.1.9.9.48.1.1.1.5.1",
          "used": "1.3.6.1.4.1.9.9.48.1.1.1.6.1"
        },
        "base_oids": {
          "processor_memory_pull": {
            "free": "1.3.6.1.4.1.9.9.48.1.1.1.5.1",
            "used": "1.3.6.1.4.1.9.9.48.1.1.1.6.1"
          },
          "io_memory_pull": {
            "free": "1.3.6.1.4.1.9.9.48.1.1.1.5.2",
            "used": "1.3.6.1.4.1.9.9.48.1.1.1.6.2"
          },
          "cpu": {
            "last_5_seconds": "1.3.6.1.4.1.9.2.1.56.0"
          }
        }
      },
      {
        "name": "demo",
        "description": "Another vendor router",
        "host": "10.0.0.1",
        "vendor": "mikrotik",
        "emulate": true,
        "interface_oids": {
          "bytes_recv": "1.3.6.1.2.1.2.2.1.10.",
          "bytes_sent": "1.3.6.1.2.1.2.2.1.16.",
          "bandwidth": "1.3.6.1.2.1.2.2.1.5."
        },
        "extends": "common",
        "cpus_oid": "1.3.6.1.2.1.25.3.3.1.2",
        "memory_oids": {
          "used": "1.3.6.1.2.1.25.2.3.1.6.65536",
          "total": "1.3.6.1.2.1.25.2.3.1.5.65536"
        },
        "base_oids": {
          "cpu": {
            "frequency": "1.3.6.1.4.1.14988.1.1.3.14.0"
          }
        }
      }
    ]
  }
}
```

You see that the settings under the "router" section are, in comparison with the initial `ScenarioConfig.json` file, extended with the oids for proper router vendors.

Let's deploy "server1" and "load-client" on the same machine coppying the content of the `seqam-docker-compose-tree/server/server1`, `seqam-docker-compose-tree/ue/load-client`, `seqam-distributed-event-manager` and `seqam-network-event-manager` there:

```shell
scp -r seqam-docker-compose-tree/server/server1 seqam-docker-compose-tree/ue/load-client seqam-distributed-event-manager seqam-network-event-manager Demo-Client:
```

`ssh` to the machine, deploy the tarballs and run them:

```shell
cd seqam-distributed-event-manager/
./load-image.sh seqam-distributed-event-manager.tar.gz 

cd ../seqam-network-event-manager/
./load-image.sh seqam-network-event-manager.tar.gz 

cd ../server1/
docker compose up -d

cd ../load-client/
docker compose up -d
```

Now, let's hit the `GET /config/ScenarioConfig.json` API again. We see that `server1` under the `server` section and `load-client` under the `ue` section are automatically extended with resolved machine IP address and the component API routes:

```json
{
  "distributed": {
    "ue": [
      {
        "name": "client",
        "component_type": "distributed_event_manager",
        "port": 9011
      },
      {
        "name": "load-client",
        "component_type": "network_event_manager",
        "port": 9012,
        "description": "load-client",
        "host": "172.30.0.1",
        "paths": [
          {
            "network_load": {
              "endpoint": "/event/network/load"
            }
          }
        ]
      }
    ],
    "server": [
      {
        "name": "server1",
        "component_type": "distributed_event_manager",
        "port": 9001,
        "description": "server1",
        "host": "172.22.174.144",
        "paths": [
          {
            "event": {
              "endpoint": "/event/"
            },
            "cpu_load": {
              "endpoint": "/event/stress/cpu_load"
            },
            "memory_load": {
              "endpoint": "/event/stress/memory_load"
            },
            "watch_device": {
              "endpoint": "/event/watch"
            }
          }
        ]
      },
      {
        "name": "server2",
        "component_type": "distributed_event_manager",
        "port": 9002
      },
      {
        "name": "load-server",
        "component_type": "network_event_manager",
        "port": 9003
      }
    ],
    "router": [
        ...
    ]
  }
}
```

Using the `GET /servers` API call, we can see the devices that submit their metrics towards the platform:

```json
[
  "server1.server"
]
```

Let's check the latest metrics on the "server1" device using the `GET /metrics` API call, setting `host` parameter to "server1.server" and `limit` parameter to "1":

```json
[
  {
    "host": "server1.server",
    "time": 1745310305.2320833,
    "cpu_state": {
      "cpu": {
        "cpu_load": [
          {
            "core": 0,
            "percentage": 1.154690865375918
          },
          {
            "core": 1,
            "percentage": 4.150003288754844
          },
          {
            "core": 2,
            "percentage": 3.151565752304053
          },
          {
            "core": 3,
            "percentage": 2.1531284018267205
          },
          {
            "core": 4,
            "percentage": 12.137503022440843
          },
          {
            "core": 5,
            "percentage": 8.143753155597844
          },
          {
            "core": 6,
            "percentage": 0.1562534219118561
          },
          {
            "core": 7,
            "percentage": 1.1546909583626475
          },
          {
            "core": 8,
            "percentage": 0.1562534219118561
          },
          {
            "core": 9,
            "percentage": 5.148440732218917
          },
          {
            "core": 10,
            "percentage": 17.12969033274789
          },
          {
            "core": 11,
            "percentage": 3.151565752304053
          },
          {
            "core": 12,
            "percentage": 3.151565752304053
          },
          {
            "core": 13,
            "percentage": 3.1515658452907824
          },
          {
            "core": 14,
            "percentage": 1.1546909583626475
          },
          {
            "core": 15,
            "percentage": 1.154690865375918
          },
          {
            "core": 16,
            "percentage": 1.154690865375918
          },
          {
            "core": 17,
            "percentage": 1.154690865375918
          },
          {
            "core": 18,
            "percentage": 5.148440732218917
          },
          {
            "core": 19,
            "percentage": 3.1515658452907824
          },
          {
            "core": 20,
            "percentage": 6.146878175682979
          },
          {
            "core": 21,
            "percentage": 0.1562534219118561
          },
          {
            "core": 22,
            "percentage": 6.146878175682979
          },
          {
            "core": 23,
            "percentage": 1.154690865375918
          }
        ],
        "t0": 1745310304.2305183,
        "t0_datetime": "2025-04-22T08:25:04.230518",
        "t1": 1745310305.2320833,
        "t1_datetime": "2025-04-22T08:25:05.232083",
        "t1_t0": 1.0015649795532227
      },
      "core_times": [
        {
          "idle": 8177791.84
        },
        {
          "idle": 8185296.13
        },
        {
          "idle": 8187008.98
        },
        {
          "idle": 8187666.6
        },
        {
          "idle": 8187574.52
        },
        {
          "idle": 8187819.54
        },
        {
          "idle": 8188892.78
        },
        {
          "idle": 8188368.06
        },
        {
          "idle": 8189801.18
        },
        {
          "idle": 8189787.98
        },
        {
          "idle": 8189749.19
        },
        {
          "idle": 8188952.53
        },
        {
          "idle": 8190525.99
        },
        {
          "idle": 8191822.37
        },
        {
          "idle": 8192427.52
        },
        {
          "idle": 8192425.49
        },
        {
          "idle": 8192903.23
        },
        {
          "idle": 8192862.74
        },
        {
          "idle": 8192958.13
        },
        {
          "idle": 8192465.5
        },
        {
          "idle": 8192170.16
        },
        {
          "idle": 8192541.44
        },
        {
          "idle": 8192655.08
        },
        {
          "idle": 8193354.75
        }
      ],
      "core_temperatures": [],
      "pressure_some": {
        "avg10": 0,
        "avg60": 0,
        "avg300": 0,
        "total": 9542365994
      },
      "pressure_full": {
        "avg10": 0,
        "avg60": 0,
        "avg300": 0,
        "total": 0
      }
    },
    "memory_state": {
      "total": 24598319104,
      "available": 20181188608,
      "pressure_some": {
        "avg10": 0,
        "avg60": 0,
        "avg300": 0,
        "total": 403704227
      },
      "pressure_full": {
        "avg10": 0,
        "avg60": 0,
        "avg300": 0,
        "total": 402950013
      }
    },
    "io_state": {
      "nic": "all",
      "bytes_sent": 1272593733759,
      "bytes_recv": 2327620710309,
      "packets_sent": 1031459376,
      "packets_recv": 1551386874,
      "pressure_some": {
        "avg10": 0.07,
        "avg60": 0.21,
        "avg300": 0.32,
        "total": 18363992158
      },
      "pressure_full": {
        "avg10": 0.07,
        "avg60": 0.21,
        "avg300": 0.32,
        "total": 18091391884
      }
    },
    "net_state": [
      {
        "nic": "lo",
        "bytes_sent": 300134629,
        "bytes_recv": 300134629,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 4095035,
        "packets_recv": 4095035
      },
      {
        "nic": "ens18",
        "bytes_sent": 38828273251,
        "bytes_recv": 1075684703243,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 329.4843637076909,
        "packets_sent": 27282053,
        "packets_recv": 126869696
      },
      {
        "nic": "docker0",
        "bytes_sent": 264553346,
        "bytes_recv": 914032,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 16539,
        "packets_recv": 10888
      },
      {
        "nic": "br-a196da213c81",
        "bytes_sent": 0,
        "bytes_recv": 0,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 0,
        "packets_recv": 0
      },
      {
        "nic": "br-6a79a1a1cef5",
        "bytes_sent": 40854481964,
        "bytes_recv": 580990046970,
        "bytes_sent_per_second": 96356.20451011552,
        "bytes_recv_per_second": 1330236.2075342524,
        "packets_sent": 228530977,
        "packets_recv": 506840024
      },
      {
        "nic": "veth2caf87e",
        "bytes_sent": 63096910,
        "bytes_recv": 122090954,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 531652,
        "packets_recv": 277840
      },
      {
        "nic": "br-e0632b092d71",
        "bytes_sent": 575350720643,
        "bytes_recv": 39442687444,
        "bytes_sent_per_second": 1318987.811044765,
        "bytes_recv_per_second": 91233.22187319382,
        "packets_sent": 270223122,
        "packets_recv": 202178095
      },
      {
        "nic": "veth0a0c455",
        "bytes_sent": 53132,
        "bytes_recv": 0,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 553,
        "packets_recv": 0
      },
      {
        "nic": "vethc744fda",
        "bytes_sent": 55962,
        "bytes_recv": 3307,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 585,
        "packets_recv": 34
      },
      {
        "nic": "veth83e9e48",
        "bytes_sent": 56744,
        "bytes_recv": 4758,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 594,
        "packets_recv": 50
      },
      {
        "nic": "veth9a0709b",
        "bytes_sent": 13064103,
        "bytes_recv": 2063614,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 11678,
        "packets_recv": 12605
      },
      {
        "nic": "vetha8989f7",
        "bytes_sent": 41246820666,
        "bytes_recv": 588427836427,
        "bytes_sent_per_second": 96356.20451011552,
        "bytes_recv_per_second": 1346716.4163444317,
        "packets_sent": 229476550,
        "packets_recv": 507931263
      },
      {
        "nic": "veth5a5c94d",
        "bytes_sent": 5102001,
        "bytes_recv": 4797202,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 80660,
        "packets_recv": 79792
      },
      {
        "nic": "veth9df885b",
        "bytes_sent": 329502690,
        "bytes_recv": 374305522,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 996297,
        "packets_recv": 926008
      },
      {
        "nic": "veth12f98e1",
        "bytes_sent": 575337732575,
        "bytes_recv": 42271120421,
        "bytes_sent_per_second": 1318987.811044765,
        "bytes_recv_per_second": 97844.87477159483,
        "packets_sent": 270212255,
        "packets_recv": 202165526
      },
      {
        "nic": "br-dcc1e4961589",
        "bytes_sent": 30551,
        "bytes_recv": 830,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 282,
        "packets_recv": 9
      },
      {
        "nic": "veth09d2a84",
        "bytes_sent": 54592,
        "bytes_recv": 956,
        "bytes_sent_per_second": 0,
        "bytes_recv_per_second": 0,
        "packets_sent": 544,
        "packets_recv": 9
      }
    ]
  }
]
```

From the "cpu_load" field, we can see that the device CPU is more or less idle now. You can see cpu preassure, memory and networking measures here as well.  

Now, let's return to the "Chat" window in the web browser and type the "help" command. It will output you a list of possible "commands":

```text
There are the following commands available: help, hello, ssh, start_module, exit, stop_module, cpu_load, memory_load, network_bandwidth, network_load, migrate, connect, disconnect, watch_device, nop. You can find detailed info about them typing help <command>
```

Let's try to apply some load on the CPU of the "server1" device. For this purpose, let's check the detailed documentaion on the `cpu_load` command, typing `help cpu_load` in the "Chat" window:

```text
cpu_load [comment:str] src_device_type:ue|server|router|5g_ue src_device_name:str time:str load:str [mode:stat|rand|inc|dec] [random_seed:int] [load_min:int] [load_max:int] [load_step:int] [time_step:int] cores:int
```

All parameters in the squared brekets are optional. Let's apply a 50% load on all the CPU cores of the "server1" by hitting the following command in the "Chat":

```shell
cpu_load src_device_type:server src_device_name:server1 time:1m load:50 cores:0
```

where `time:1m` means that the load will last for one minute; `cores:0` means that the load will be applied on all the CPU cores.

While the command is being executed, let's check the output of the `GET /metrics` API call:

```json
[
  {
    "host": "server1.server",
    "time": 1745311383.4414678,
    "cpu_state": {
      "cpu": {
        "cpu_load": [
          {
            "core": 0,
            "percentage": 53.09985399783833
          },
          {
            "core": 1,
            "percentage": 66.07223487022137
          },
          {
            "core": 2,
            "percentage": 57.09135587621341
          },
          {
            "core": 3,
            "percentage": 54.097729513899296
          },
          {
            "core": 4,
            "percentage": 60.08498214559312
          },
          {
            "core": 5,
            "percentage": 54.097729513899296
          },
          {
            "core": 6,
            "percentage": 56.09348036015245
          },
          {
            "core": 7,
            "percentage": 62.08073308478067
          },
          {
            "core": 8,
            "percentage": 57.09135587621341
          },
          {
            "core": 9,
            "percentage": 58.089231299339986
          },
          {
            "core": 10,
            "percentage": 55.095604937025875
          },
          {
            "core": 11,
            "percentage": 52.10197857471176
          },
          {
            "core": 12,
            "percentage": 52.10197857471176
          },
          {
            "core": 13,
            "percentage": 53.09985409077272
          },
          {
            "core": 14,
            "percentage": 53.09985399783833
          },
          {
            "core": 15,
            "percentage": 58.089231206405586
          },
          {
            "core": 16,
            "percentage": 49.10835230533203
          },
          {
            "core": 17,
            "percentage": 32.14446964750832
          },
          {
            "core": 18,
            "percentage": 54.097729513899296
          },
          {
            "core": 19,
            "percentage": 53.09985409077272
          },
          {
            "core": 20,
            "percentage": 53.09985399783833
          },
          {
            "core": 21,
            "percentage": 55.09560502996027
          },
          {
            "core": 22,
            "percentage": 56.09348036015245
          },
          {
            "core": 23,
            "percentage": 60.08498214559312
          }
        ],
        "t0": 1745311382.4393387,
        "t0_datetime": "2025-04-22T08:43:02.439339",
        "t1": 1745311383.4414678,
        "t1_datetime": "2025-04-22T08:43:03.441468",
        "t1_t0": 1.002129077911377
      },
      ...
]
```

You see, that the CPU load on all the cores is increased to average of 50% in comparison with the "idle" state that we observed before.

Now let's deploy the "server2", "load-server" and "net-spy" components on the `Demo-Server` machine:

```shell
cd bare-composes/

scp -r seqam-distributed-event-manager/ seqam-network-event-manager/ seqam-docker-compose-tree/server/server2/ seqam-docker-compose-tree/server/load-server/ seqam-net-spy/ Demo-Server:

ssh Demo-Server

cd seqam-distributed-event-manager/
./load-image.sh seqam-distributed-event-manager.tar.gz

cd ../seqam-network-event-manager/
./load-image.sh seqam-network-event-manager.tar.gz

cd ../seqam-net-spy/
./load-image.sh seqam-net-spy.tar.gz

cd ../server2/
docker compose up -d

cd ../load-server/
docker compose up -d

cd ../seqam-net-spy/
docker compose up -d
```

Please note, that the server-part of the [example application](#1-an-example-app) is also already deployed on the same `Demo-Server` machine.

Let's check the output of the `GET /servers` API:

```json
[
  "server1.server",
  "server2.server"
]
```

We see that now it outputs the two devices.

The change is also visible in the `GET /config/ScenarioConfig.json` API:

```json
{
  "distributed": {
    ...
    "server": [
      {
        "name": "server1",
        "component_type": "distributed_event_manager",
        "port": 9001,
        "description": "server1",
        "host": "172.22.174.144",
        "paths": [
          {
            "event": {
              "endpoint": "/event/"
            },
            "cpu_load": {
              "endpoint": "/event/stress/cpu_load"
            },
            "memory_load": {
              "endpoint": "/event/stress/memory_load"
            },
            "watch_device": {
              "endpoint": "/event/watch"
            }
          }
        ]
      },
      {
        "name": "server2",
        "component_type": "distributed_event_manager",
        "port": 9002,
        "description": "server2",
        "host": "172.22.174.142",
        "paths": [
          {
            "event": {
              "endpoint": "/event/"
            },
            "cpu_load": {
              "endpoint": "/event/stress/cpu_load"
            },
            "memory_load": {
              "endpoint": "/event/stress/memory_load"
            },
            "watch_device": {
              "endpoint": "/event/watch"
            }
          }
        ]
      },
      {
        "name": "load-server",
        "component_type": "network_event_manager",
        "port": 9003,
        "description": "load-server",
        "host": "172.22.174.142",
        "paths": [
          {
            "network_load": {
              "endpoint": "/event/network/load"
            }
          }
        ]
      }
    ],
    ...
  }
}
```

where the "server2" and "load-server" are now enriched with their appropriate IP addresses and URI paths.

Now, let's put a network load between the `load-client` and `load-server` devices. For this purpose, we ask for a help in the "Chat" window:

```shell
help network_load
```

that outputs
```text
network_load [comment:str] src_device_type:ue|server|router|5g_ue src_device_name:str time:str load:str [mode:stat|rand|inc|dec] [random_seed:int] [load_min:int] [load_max:int] [load_step:int] [time_step:int] [interface:str] [dst_device_type:ue|server|router|5g_ue] [dst_device_name:str]
```

The load value is in Megabits and we should specify the source and destination for the network traffic stress to be applied:

```shell
network_load src_device_type:ue src_device_name:load-client time:1m load:500 dst_device_type:server dst_device_name:load-server
```

While the above command is being executed, let's get the "server1" metrics using the `GET
/metrics` API and compare the "bytes_sent_per_second" network readings for the ens18 interface in the "idle" and "stressed" states:

```text
IDLE:
{
  "nic": "ens18",
  "bytes_sent": 38828273251,
  "bytes_recv": 1075684703243,
  "bytes_sent_per_second": 0,
  "bytes_recv_per_second": 329.4843637076909,
  "packets_sent": 27282053,
  "packets_recv": 126869696
}

UNDER STRESS:
{
  "nic": "ens18",
  "bytes_sent": 39083440208,
  "bytes_recv": 1075702505853,
  "bytes_sent_per_second": 62583735.639007784,
  "bytes_recv_per_second": 95971.2765071737,
  "packets_sent": 27297522,
  "packets_recv": 126909867
}
```

It means that a lot of data (a bit more than `500` Mbits) is being sent every second from the `Demo-Client` machine where the `load-client` and `server1` are deployed.
