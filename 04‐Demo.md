## SeQaM Demo

The platform allows to experiment on how different conditions in the edge environment affect the response time (end to end latency) of a user application.


### 1. An example App

In order to be aware of how environment conditions affect an application latencies, we need to instrument the app using [Open Telemetry](https://opentelemetry.io/).

As an example, let's instrument a real-time video processing app. This app implements one of the autonomous driving tasks recognizing traffic signs. 

The below picture illustrates this application running.


### 2. Instrument the App

The app consist of a client and a server parts.

In the below code snippet you can see a span hierarchy for the client part. The 'e2e-latency' span comprises the four sub-spans '1-client-preprocessing', '2-client-send-data', '3-client-receive-data' and '4-client-render-result':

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

The 'e2e-latency' span lasts the whole time that was required to get a frame from a camera, prepare it for sending over network ('1-client-preprocessing'), the time required to deliver the frame with the tracer context to the server part, and the time to detect the traffic signs by the server part  ('2-client-send-data' and additional spans produced by the server within the transferred tracer context), time to deserialize that detected signs by the client part ('3-client-receive-data'), and, finally, time to render the frame with detected traffic signs on the user display ('4-client-render-result').

The server part is implemented as a stateless application that processes incoming HTTP POST requests from clients and instrumented as follows:

```python
@app.post('/detect-traffic-signs')
def detect_traffic_signs(frame: Frame, tracer_context: Context) -> DetectedTrafficSigns:
    with tracer.start_as_current_span("server-main", context=tracer_context):
        with tracer.start_as_current_span('server-read-data'):
            processed_frame = process_frame(frame)
        with tracer.start_as_current_span('3-server-processing'):
            return infer_traffic_signs(processed_frame)
```

The client part is running all the time until user decides to stop it and continuously asks the server part to process frames from the camera. This leads to a big amount of the above named spans with different durations.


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

states that two user-equipment (ue) devices named "client" and "load-client" shall run "distributed_event_manager" and "network_event_manager" components, respectively; two server devices named "server1", "server2" shall run "distributed_event_manager" component and one server device with name "load-server" shall run "network_event_manager"; and, finally, there are two router devices "router1" and "demo" that will be observed using the SNMP protocol. The "sampling_interval" parameter specifies the router sampling rate in milliseconds. If no "sampling_interval" provided, then the default of 5000 milliseconds is applied.

The IP addresses of all the devices, except of routers, will be resolved automatically while the components are starting up.

The platform allows us to control all the declared devices and to observe their status using so-called commands.


### 4. Control platform

#### 4.1. Starting the platform and deploying the components

Let's update the `SEQAM_CENTRAL_HOST` variable with the domain name of the machine `Demo-Client`, where we are going to deploy the central component and the `MECS_WARE_5G_URL`, `MECS_WARE_5G_LOGIN`, `MECS_WARE_5G_PASSWORD` with the 5G controlling software credentials in the `env` file of the configuration dot-folder `~/.seqam_fh_dortmund_project_emulate`.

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
client@emulate-141:~$ cd seqam-distributed-event-manager/
client@emulate-141:~/seqam-distributed-event-manager$ ls
load-image.sh  seqam-distributed-event-manager.tar.gz
client@emulate-141:~/seqam-distributed-event-manager$ ./load-image.sh seqam-distributed-event-manager.tar.gz 
82921822e6ac: Loading layer  55.35MB/55.35MB
6585dd3db488: Loading layer  34.23MB/34.23MB
Loaded image: fh-dortmund/seqam/seqam-distributed-event-manager:v0.27.1-20250415

client@emulate-141:~/seqam-distributed-event-manager$ cd ../seqam-network-event-manager/
client@emulate-141:~/seqam-network-event-manager$ ls
load-image.sh  seqam-network-event-manager.tar.gz
client@emulate-141:~/seqam-network-event-manager$ ./load-image.sh seqam-network-event-manager.tar.gz 
3364bbd4e12f: Loading layer  19.61MB/19.61MB
8ccc9ca53332: Loading layer  7.967MB/7.967MB
31eed14a01f3: Loading layer  22.49MB/22.49MB
Loaded image: fh-dortmund/seqam/seqam-network-event-manager:v0.27.1-20250415

client@emulate-141:~/seqam-network-event-manager$ cd ../server1/
client@emulate-141:~/server1$ ls
docker-compose.yaml
client@emulate-141:~/server1$ docker compose up -d
[+] Running 1/1
 ⠿ Container seqam-distributed-event-manager-server1-server  Started       0.7s

client@emulate-141:~/server1$ cd ../load-client/
client@emulate-141:~/load-client$ ls
docker-compose.yaml
client@emulate-141:~/load-client$ docker compose up -d
[+] Running 2/2
 ⠿ Network load-client_default                           Created           0.1s
 ⠿ Container seqam-network-event-manager-load-client-ue  Started           0.9s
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

Let's deploy similar way the "server2" and "load-server" components on the `Demo-Server`:

```shell

```

