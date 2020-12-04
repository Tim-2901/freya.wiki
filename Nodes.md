A **Node** is a device (like an esp32) that manages **Sensors** and **Actuators**. It connects to the server via **MQTT**.<p>

A **Node** is structured as follows <p>

## Node <p>
**name**: Name of the Node <p>
**type**: Type of the Board (e.g. esp32) <p>
**sensors**: An Array containing a number of **Sensors** managed by this node <p>
**actuators**: An Array containing a number of **__Actuators__** managed by this node <p>