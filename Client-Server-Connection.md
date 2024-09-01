# Server
Implemented a basic server with JSON Protocol V:0.1 (Verbindungsaufbau), that sends messages to the client.
The server has a port number 500, and runs on localhost. 

```java
Server 
    - SERVER_PORT : int;
    - logger : Logger;
    - messageHandler : MessageHandler
    - protocolVersion : String 
    - clientsCounter : int
    - connections : ArrayList<Connection> 
    - players : ArrayList<Player>
```

# Client
Implemented Client class, which connects with a server on the same port and IP.

First, a socket is created to connect to the server with a specific IP and Port, then a new thread is started to read the incoming messages from the server.

The client waits for the server to respond, until it gets the JSON Message with the body "Hello Client".

The attribute waitingForHelloClient is changed to false by json.MessageHandler class specifically in the handleHelloClient method, so after that it stops waiting and exit the while loop.

The client informs the server about his group, and if the client is an AI and its protocol version.


# Authors:
Viktoria, Mohamad