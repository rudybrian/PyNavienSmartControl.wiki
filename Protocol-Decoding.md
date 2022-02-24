The Navien SmartControl implementation consists of two different sets of protocols a RESTful API, and a binary protocol.

You must first authenticate with the REST API, and then make a TCP socket connection to port 6001 for the binary protocol. All major functions for interacting with a device are performed via the binary protocol. 