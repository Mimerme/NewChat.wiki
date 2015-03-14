# Client
The client interacts with the server by sending and recieving events and displaying them to the user.

### Parameters
__createRoom __ - create a room, if the room exists then this parameter is ignored [function]

_addUser _ - adds a user on connection, or when the initial user list is retrieved [function]

_displayMessage _ - append the supplied message [function]

_renew _ - redirects to a URL to renew the room [function]

_canRenew _ - fired when the room can be renewed [event]

_description _ - set the room's description. This parameter is only used when the createRoom parameter is specifed and valid [var]

_room _ - the room specified [var]

_URL _ - the URL for renewals [var]

_REDIRECT_URL _ - the URL to redirect to when the room times out [var]

_nick _ - join a room with the specified nickname [var]
