The platform implements 3 different types of components that are to be integrated with the edge computing scenario.

![Emulate Edge Diagnostics Platform Architecture](imgs/architecture_3.png)

* [**Central**](#1-central-components): These are the components that represent the core of SeQaM, implementing all its functionalities.
* [**Distributed**](#2-distributed-components): These are the components that must be allocated together with the user equipment devices and servers that allocate the edge application (client and server). These components communicate with the central components to send data collected or execute events (e.g. trigger a cpu-load event in the distributed component)
* [**Network**](#3-network-components): These components are used to collect data and generate events in the network devices. As for now, the bandwidth event only works for emulated components.


> 📝 **Note:**  The Service Planner and the Edge & Network Infrastructure Manager are components that do not belong to SeQaM, but interact with it. Both should be part of edge computing scenarios.

> * **Service Planner:** The platform abstracts this component, as each edge application may have distinct criteria for ensuring service quality. For example, key service quality metrics can be reducing the overall processing time (E2E latency), or the time measured from the occurrence of a service quality degradation event (e.g., overloaded server, congested network) until the initiation of corrective action (e.g. task offloading, service migration), or even reducing energy consumption. This component can retrieve data from SeQaM using the API and the user is free to create its own logic for service planning.

> * **Edge & Network Infrastructure Manager:** There is a requirement for a master who oversees resource allocation and orchestration, workload distribution, network awareness, and matchmaking. In the architecture, the Edge and Network Infrastructure Manager is an abstract representation of an entity that manages the edge infrastructure within the network of a particular provider. This component can retrieve data from SeQaM using the API and implement some logic, or receive actions determined by the Service Planner that need to be implemented at the network or infrastructure level (e.g. assign more network bandwidth, increase the computing resources assigned to an application in the edge server, etc.). 





# Components

# 1. Central Components

The central components represent the core of the SeQaM platform and are to be deployed isolated from the distributed and network components.

## Architecture

![Central Componet Architecture](imgs/central.png)

### 1. Central Collector

SeQaM uses [SigNoz](https://github.com/SigNoz/signoz) as the general tool for collection. The data is gathered using [OpenTelemetry](https://opentelemetry.io/) from the distributed components and sent to the distributed collectors. From there, each distributed collector sends to the central collector, which in turn stores the spans, logs, and metrics in a [clickhouse](https://clickhouse.com/) database.

### 2.  Web Frontend Console

This component provides a graphical user interface (GUI) that allows users to type plain-text commands to interact with SeQaM. It also facilitates reading status and error messages from various components. The Web Frontend Console operates on port `:8000` of the Central Component. For more details on the available commands, refer to the [Commands](v1.0/Platform%20Interaction#commands) section.

### 3. Command Translator

This component receives the commands from both, the console and the experiment dispatcher modules and translates them into a readable format for the program (JSON). The data is further sent to the event orchestrator module. The validation of a command is done here.

### 4. Event Orchestrator

This component is responsible for generating all events within SeQaM. It manages internal events between central components and distributed events from central components to distributed components. Requests are processed via REST API calls.

### 5. Experiment Dispatcher

This component helps with the creation of experiments. An experiment is a determined set of actions that occur in a determined order and at a specific time. The module reads the events described in `ExperimentConfig.json` and sequentially executes them.

More details on how to create experiments are described [here](v1.0/Configuration%20Files).

### 6. API

This component provides integration capabilities with SeQaM, allowing for programmatic interactions through well-defined endpoints to access the raw collected data and statistics. This information allows for the implementation of Service Planners that generate actuating mechanisms to ensure service quality. The API is detailed in the [API Specification](https://git.inf.fh-dortmund.de/01/smart-edge-lab/emulate-edge-diagnostics-platform/-/blob/seqam_spec/seqam-specification.md?ref_type=heads&plain=0#8-api).

## Installation Guide of Central Components

For instructions on installing and setting up the necessary components, refer to the [Installation Guide](v1.0/Installation#deploying-distributed-components).

# 2. Distributed Components

These components are to be run in both `UEs` and `Servers` in your edge environment. Represent the element required by SeQaM to handle collection and events.

The collection includes traces and metrics.

1. **Traces** are sent by your edge application once you have instrumented it using OpenTelemetry.
2. **Metrics** are host metrics collected by the distributed collector, such as CPU, Memory, Network, etc. These are sent at regular intervals to the Central Collector.

If you don't care about these metrics, you can simplify the SeQaM architecture by directly pointing your OTLP endpoint in your client and server part to the Central Collector IP address. In such a case, you don´t need to run the Distributed Collector.

## Architecture

![Achitecture of distributed componets](imgs/distributed.png)

### 1. Distributed Collector

The Distributed Collector is mainly used to gather host metrics from the UEs and/or Servers where your application might run. Consider installing a Distributed Collector in each system where you want to collect metrics. The metrics collected are defined in the `host metrics` section of the `config.yaml` file

### 2. Distributed Event Manager

This component is used to receive all the calls from the central component in SeQaM. It handles the infrastructure events, such as CPU and memory load. It also triggers the Distributed Collector.

### 3. stress_ng

[stress_ng](https://wiki.ubuntu.com/Kernel/Reference/stress-ng) is used to generate stress on the distributed devices, including CPU, memory, and other resources. It automatically runs inside the provided container and is utilized to simulate various load conditions.

### 4. Custom Application

The Custom Application represents your custom server or client application. Ensure that your custom application is configured to communicate with the Distributed or Central Collector while instrumenting it.

## Installation Guide of Distributed Components

For instructions on installing and setting up the necessary components, refer to the [Installation Guide](v1.0/Installation#deploying-distributed-components).


# 3. Network Components

The Network Components are used to collect data from network devices and simulate network conditions and traffic using the platform. As for now, the latest is supported using `iperf3` to generate network traffic, working in conjunction with the Event Orchestrator from the SeQaM component to handle network-related events. 

These components are mainly intended to be used in emulated and laboratory environments. In real-world setups, the real network conditions are already there. For emulating a network topology, we use [containerlab](https://containerlab.dev/), but any other tool could be adapted. [Here](url), you can find a detailed explanation of how to set up containerlab to work with SeQaM. However, you can still implement your network with routers, and devices and use SeQaM there.

## Architecture

![Arctitecture of Network Componets](imgs/network.png)

The **load client** generates network traffic by transmitting data over TCP to stress the connection between distributed nodes. The **load server** receives this traffic, measuring network performance in real-time. This setup effectively simulates network conditions such as congestion and bandwidth constraints, allowing the platform to evaluate the performance under real-world network loads.

### 1. Network Event Manager

This component orchestrates the interaction between the elements required to generate network load: the load client and load server. We recommend that these components be two separate entities (Machines or VMs) that are connected to the network topology to be able to generate the traffic conditions. 

### 2. Network Traffic Simulator

In the Network Components, `iperf3` serves two primary roles: as a load client and as a load server. The load client uses `iperf3` in client mode to generate network traffic. Conversely, the load server runs `iperf3` in server mode to receive the traffic produced by the load client.

#### Placement

Correct placement of the load client and load server is crucial for accurate network simulation. The load server should be positioned within the distributed server network, enabling it to receive and measure traffic generated by the load client effectively. The load client, on the other hand, should be located within the distributed client network. This setup ensures that the traffic is generated and routed correctly through the network. In short, make sure that the traffic generated has the same direction of flow as your edge application (from client to server).

It is important to avoid reversing the placement of the load client and load server. If they are incorrectly placed, the direction of traffic generation will be reversed, leading to potential inaccuracies in the simulation due to queuing or scheduling issues. The network component that comes together with the repo, can be used as a load client or load server.

## Installation Guide of Network Components

For instructions on installing and setting up the necessary components, refer to the [Installation Guide](v1.0/Installation#deploying-distributed-components).

<div align="center">
  <a href="release1/01-SeQaM" style="padding: 10px 20px; background-color: #007bff; color: white; text-decoration: none; border-radius: 5px;">← SeQaM</a>
  <span style="display: inline-block; width: 1px; height: 10px; background-color: #ccc; margin: 0 10px;"></span>
  <a href="release1/03-Installation" style="padding: 10px 20px; background-color: #007bff; color: white; text-decoration: none; border-radius: 5px;">Installation →</a>
</div>
