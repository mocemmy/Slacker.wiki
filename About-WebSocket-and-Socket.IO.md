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

WebSocket is not secure, so avoid using WebSocket for sending sensitive information.

Check out the article from Heroku:
https://devcenter.heroku.com/articles/websocket-security

## Socket.IO

### What is Socket.IO?

### Socket.IO vs WebSocket?

### Socket.IO Features

### Socket.IO in this project