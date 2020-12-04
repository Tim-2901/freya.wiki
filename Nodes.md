A Node is a device (like an esp32) that manages sensors and actuators. It connects to the server via MQTT.

A node is structured as follows

# Node #
## name: ## Name of the Node
## type: ## Type of the Board (e.g. esp32)
## sensors: ## An Array containing a number of ### Sensors ### managed by this node
## actuators: ## An Array containing a number of ### Actuators ### managed by this node