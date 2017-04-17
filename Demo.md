# Introduction

The World of Warcraft Online Simulator provides players with a tool to use the open-source SimulationCraft tool without any programming knowledge. 

# Technologies

![Technology Stack](https://github.com/cmatheny/wow-simc-app/blob/master/docs/images/tech-stack.png)

# System Architecture

![System Architecture](https://github.com/cmatheny/wow-simc-app/blob/master/docs/images/architecture.png)

# WebSockets

Relatively new protocol (2011) that allows bi-directional communication between client and server

![WebSocket Overview](https://github.com/cmatheny/wow-simc-app/blob/master/docs/images/websockets.png)

# Server Workflow

![Server Workflow](https://github.com/cmatheny/wow-simc-app/blob/master/docs/images/workflow.png)

# Docker Builds

### SimulationCraft Container
* Built from Alpine Linux base image
* Pulls most recent git commit on stable branch
* Builds SimulationCraft executable from source code
* Removes source code
* Final image size ~62 MB

### API Container
* Built from SimulationCraft container base image
* Built when SimulationCraft container or API source code is updated
* Installs minimal Python and dependencies
* Loads Python source files
* runs python with script run.py on execution
* Final image size ~130 MB

# Client-side demonstration

[Frontend Demo](http://localhost:8383/wow-simc-app/index.html#!/simulate)

# Future Work

* Allow character editing before simulation (Equipment, Talents, Stats)
* Provide simplified summary to quickly view results
* Provide database/ persistence API to save characters and simulations