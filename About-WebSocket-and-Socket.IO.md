# About WebSocket and Socket.IO

This page is for information related to the WebSocket and Socket.IO technologies used in our slack clone app.

## WebSocket

### What is WebSocket?

WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection.

### WebSocket vs HTTP?

The WebSocket protocol enables interaction between a [web browser](https://en.wikipedia.org/wiki/Web_browser) (or other [client](https://en.wikipedia.org/wiki/Client_(computing)) application) and a [web server](https://en.wikipedia.org/wiki/Web_server) with lower overhead than half-duplex alternatives such as HTTP [polling](https://en.wikipedia.org/wiki/Polling_(computer_science)), facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open. In this way, a two-way ongoing conversation can take place between the client and the server.

Simply put, HTTP requires the client to send requests to the server to retrieve messages, while in WebSocket, the server automatically sends messages to the client when the server receives new messages.

### Usage and Application of WebSocket

WebSocket is widely used in real-time applications, such as:
1. Real-time Feeds
2. Real-time Multiplayer Gaming
3. Real-time Collaborative Editing
4. Real-time Data Visualization
5. Real-time Multimedia Chat
6. Audio / Video Chat with WebRTC
7. E-Learning Applications
8. Real-time Location Apps
9. Real-time User Behavior
10. Real-time Sports / Event Updates


### Safety and Security of WebSocket

WebSocket is not secure, so avoid using WebSocket for sending sensitive information. The WebSocket protocol doesn’t handle authorization or authentication. To solve the WebSocket authentication problem, we need a token-based authentication system. Generally speaking, it works like this:

* When the client-side code decides to open a WebSocket, it contacts the HTTP server to obtain an authorization token.

* The server generates this token. It typically contains some sort of user/account ID, the IP of the client requesting the token, a timestamp, and any other sort of internal record keeping you might need.

* The server stores this token (i.e. in a database or cache), and also returns it to the client.

* The client opens the WebSocket connection, and sends this token as part of an initial handshake.

* The server can then compare this token, check source IPs, verify that the token hasn’t been re-used and hasn’t expired, and do any other sort of permission checking. If all goes well, the WebSocket connection is now verified.

Check out the article from Heroku:
https://devcenter.heroku.com/articles/websocket-security

## Socket.IO

### What is Socket.IO?

Socket.IO is a library that enables real-time, bidirectional, and event-based communication between the browser and the server. The client and server implementation of Socket.IO is not limited to JavaScript. Socket.IO client is a "slight" wrapper around the WebSocket API. The client will try to establish a WebSocket connection if possible, and will fall back on HTTP long polling if not. In 2020, 97% of all browsers supported WebSocket.

### Socket.IO vs WebSocket?

Socket.IO is NOT a WebSocket implementation. Although Socket.IO indeed uses WebSocket as a transport when possible, it adds additional metadata to each packet. That is why a WebSocket client will not be able to successfully connect to a Socket.IO server, and a Socket.IO client will not be able to connect to a plain WebSocket server either.

Socket.IO is not meant to be used as a background service for mobile applications. The Socket.IO library keeps an open TCP connection to the server, which may result in a high battery drain for your users.


### Socket.IO Features

Here are the features provided by Socket.IO over plain WebSockets: 
1. reliability (fallback to HTTP long-polling in case the WebSocket connection cannot be established) 
2. automatic reconnection 
3. packet buffering 
4. acknowledgments 
5. broadcasting to all clients or to a subset of clients (what we call "Room") 
6. multiplexing (what we call "Namespace")

### Socket.IO in this project

The frontend of this project is built with React.JS. So the Socket.IO client can reference the JavaScript version of Socket.IO. 

Here is the link for installation: https://socket.io/docs/v3/client-installation/ 

Here is the link for using React: https://socket.io/how-to/use-with-react

The backend of this project uses Flask and Python. So, we need to use Flask-SocketIO. And here is the link https://flask-socketio.readthedocs.io/en/latest/intro.html



