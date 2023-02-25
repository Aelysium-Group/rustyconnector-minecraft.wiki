So you’d like to switch to RustyConnector?
Here’s a crash course on how to get started!
First things first, let’s understand how the plug-in works.

## Installation
Creating a RustyConnector network involves setting up RC on your Velocity server (We refer to the Velocity version of RustyConnector as simply: “RC-Velocity” in these docs) and also setting it up on your individual Paper servers (We refer to the Paper version of RustyConnector as simply: “RC-Paper” in these docs.)
Additionally you will need to setup a Redis database so that you servers can talk to each other!

## How it works
All RustyConnector communication happens over the Redis database connection. Any time “data channel” or “message” is mentioned, we are referring to the Redis database.

RC-Velocity is the main powerhouse of your RustyConnector Network. On-boot, RC-Velocity will load your configs and begin listening for RC-Paper servers on the data channel.
Anytime an RC-Paper server boots, RC-Paper will automatically send a registration request to RC-Velocity. RC-Velocity will compare its private key to that of RC-Paper and if it matches, RC-Paper will be registered into one of the predefined server families. (More on families later)

If an RC-Paper server is shutdown or crashes, it will attempt to inform RC-Velocity that it is dead. If the attempt is successful, RC-Velocity will automatically unregistered RC-Paper from the network and players will no longer be able to connect to that particular Paper server.

