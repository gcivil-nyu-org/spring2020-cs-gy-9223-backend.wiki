# User Personas

## Hardware daemon (OBU)
The hardware daemon manages the sensor and other physical elements. It sends data to the onboard server, without any concern about how the data is used or stored. It is the source of truth.

## HUD/Dashboard (OBU)
This onboard interface shows the vehicle driver real-time status of sensors measurements.

## Website server (Cloud remote)
Website server communicate with the cloud system to generate and serve the website.

## Pit crew (Onsite laptop)
Pit crew interacts with the telemetry software on the computer. This software can monitor and control respective components onboard or in the cloud server. Pit crew manages the events, sensors, and data.

# Epics

Here is a breakdown of our epics.

![Epics breakdown](https://imgur.com/E8okyRk.png)