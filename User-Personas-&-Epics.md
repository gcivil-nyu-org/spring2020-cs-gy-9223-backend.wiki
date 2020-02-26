# 👥 User Personas

![Context Diagram](https://i.imgur.com/jZUmYzq.png)

### Hardware daemon (OBU)
The hardware daemon manages the sensor and other physical elements. It sends data to the onboard server, without any concern about how the data is used or stored. It is the source of truth.

### HUD/Dashboard (OBU)
This onboard interface shows the vehicle driver real-time status of sensors measurements.

### Website server (Cloud remote)
Website server communicate with the cloud system to generate and serve the website.

### Pit crew UI (Onsite laptop)
Pit crew interacts with the telemetry software on the computer. This software can monitor and control respective components onboard or in the cloud server. Pit crew manages the events, sensors, and data.

----

# 🏔 Epics

Here is a breakdown of our epics.

![Epics breakdown](https://imgur.com/E8okyRk.png)

### Data Transmission

- Keep active connections between endpoints

- Send duplex data between endpoints, including commands and data payloads

### Data Storage

- Design the flexible data model

- Query data by motorsports race events

- Query data by sensors

- Data diffing and syncing between different endpoints

- Buffer data when vehicle out of range

### API Design

- API with frontend/UI

- API with the hardware daemon

- Verify different possible ways to design and implement the API

- Analyze the features and limitations of the API in the current codebase

- Verify if we need and how we work with authentication on the API

### Backup

- On-demand backup

- Periodic auto backup

