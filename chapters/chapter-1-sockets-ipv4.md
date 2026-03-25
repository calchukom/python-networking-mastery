# Chapter 1: Sockets and IPv4

## Introduction
In networking, sockets are the endpoints of communication between two machines. A socket is created and used for sending and receiving data in network programming. This chapter will explore what sockets are, how IPv4 fits into networking, and provide examples of simple client-server programming.

## What are Sockets?
Sockets provide a way for software applications to communicate over a computer network. They enable the physical communication between systems. Here are the key concepts:

- **Socket Types:** There are two primary types of sockets: stream sockets (TCP) and datagram sockets (UDP).
  - **Stream Sockets (TCP):** Use transmission control protocol for reliable byte stream communication.
  - **Datagram Sockets (UDP):** Use user datagram protocol for low-latency applications, but without guarantee of delivery.

- **Socket API:** Most programming languages provide a Socket API for creating sockets, binding to ports, listening for connections, and sending/receiving data.

## Introduction to IPv4
IPv4 (Internet Protocol version 4) is the fourth version of the Internet Protocol (IP), which is used to identify devices on a network. It uses a 32-bit address scheme allowing for over 4 billion unique addresses.

- **IPv4 Address Format:** An IPv4 address is represented as four decimal numbers separated by dots (e.g., 192.168.1.1).
- **Subnetting:** This is the practice of dividing a network into smaller logical segments to improve performance and security.

## Simple Client/Server Example
### Server Code (TCP)
Below is a simple example of a TCP server. The server listens for incoming connections and sends a welcome message:

```python
import socket

# Create a socket object
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define host and port
host = '127.0.0.1'
port = 65432

# Bind the socket to the host and port
server_socket.bind((host, port))

# Enable the server to accept connections
server_socket.listen(5)
print('Server is listening for connections...')

while True:
    # Accept an incoming connection
    client_socket, addr = server_socket.accept()
    print(f'Connection from {addr} has been established!')
    client_socket.send(b'Welcome to the server!')
    client_socket.close()
```  

### Client Code (TCP)
The following is a simple example of a TCP client that connects to our server:

```python
import socket

# Create a socket object
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define host and port
host = '127.0.0.1'
port = 65432

# Connect to the server
client_socket.connect((host, port))

# Receive the welcome message
message = client_socket.recv(1024)
print(message.decode())

# Close the connection
client_socket.close()
```

## Conclusion
In this chapter, we covered the basics of sockets, IPv4 addressing, and a simple client-server programming example. Sockets are foundational to network communication, allowing for flexible and robust applications over the internet.