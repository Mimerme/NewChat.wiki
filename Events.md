# **Connection Events**

Connection - called when player joins the io() [client -> server] [calls init event]

Disconnect - called when player leaves the io() [client -> server]

Init - called when user connects to io and retrieves the parameters needed (eg. time, room list, version) [client -> server -> client]

UserConnectionAttempt - called when user attempts to join room [client -> server] @param room

# **Room Events**

# **Exceptions**

UserConnectionFailed - called when user fails to join a room [server -> client] @param failedReason