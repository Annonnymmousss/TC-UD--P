# TCP vs UDP Connection Examples

An educational repository demonstrating the fundamental differences between TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) through practical Node.js examples.

## 📚 Table of Contents

- [Overview](#overview)
- [TCP vs UDP Comparison](#tcp-vs-udp-comparison)
- [TCP Example](#tcp-example)
- [UDP Example](#udp-example)
- [Running the Examples](#running-the-examples)
- [Testing the Connections](#testing-the-connections)
- [Key Differences Explained](#key-differences-explained)
- [When to Use Which Protocol](#when-to-use-which-protocol)
- [Learning Resources](#learning-resources)

## 🌐 Overview

This repository contains simple Node.js implementations of both TCP and UDP servers to help understand the core differences between these two transport layer protocols. Both protocols are fundamental to network communication but serve different purposes and have distinct characteristics.

## ⚖️ TCP vs UDP Comparison

| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection** | Connection-oriented | Connectionless |
| **Reliability** | Reliable delivery | Best-effort delivery |
| **Ordering** | Guaranteed order | No order guarantee |
| **Speed** | Slower (due to overhead) | Faster (minimal overhead) |
| **Data Integrity** | Error checking & correction | Basic error checking |
| **Flow Control** | Yes | No |
| **Congestion Control** | Yes | No |
| **Header Size** | 20-60 bytes | 8 bytes |
| **Use Cases** | Web browsing, email, file transfer | Gaming, streaming, DNS |

## 🔗 TCP Example

### Code: `tcp.js`

```javascript
const net = require("net")

const server = net.createServer(socket => {
    socket.write("Hello.")
    socket.on("data", data => {
        console.log(data.toString())
    })
})

server.listen(8070)
```

### How TCP Works

**TCP (Transmission Control Protocol)** is a connection-oriented protocol that ensures reliable data transmission between devices.

#### Key Characteristics:

1. **Connection Establishment**: TCP uses a "three-way handshake" to establish a connection
   - Client sends SYN (synchronize)
   - Server responds with SYN-ACK (synchronize-acknowledge)
   - Client sends ACK (acknowledge)

2. **Reliable Delivery**: Every packet sent must be acknowledged by the receiver
3. **Ordered Delivery**: Data arrives in the same order it was sent
4. **Error Detection & Correction**: Corrupted packets are retransmitted
5. **Flow Control**: Prevents overwhelming the receiver
6. **Connection Termination**: Proper connection teardown process

#### What the TCP Example Does:

- Creates a TCP server listening on port 8070
- When a client connects, immediately sends "Hello."
- Listens for incoming data from connected clients
- Maintains the connection until explicitly closed

## 📡 UDP Example

### Code: `udp.js`

```javascript
const dgram = require('dgram');
const socket = dgram.createSocket('udp4');

socket.on('message', (msg, rinfo) => {
  console.log(`server got: ${msg} from ${rinfo.address}:${rinfo.port}`);
});

socket.bind(8081);
```

### How UDP Works

**UDP (User Datagram Protocol)** is a connectionless protocol that provides fast, lightweight data transmission.

#### Key Characteristics:

1. **No Connection Setup**: Data can be sent immediately without establishing a connection
2. **Fire and Forget**: No acknowledgment of received packets
3. **No Ordering Guarantee**: Packets may arrive out of order
4. **Minimal Overhead**: Very small header size (8 bytes)
5. **No Flow Control**: Sender can overwhelm receiver
6. **Speed**: Much faster than TCP due to minimal overhead

#### What the UDP Example Does:

- Creates a UDP socket bound to port 8081
- Listens for incoming UDP messages from any client
- Displays received messages along with sender information
- No connection state is maintained

## 🚀 Running the Examples

### Prerequisites

- Node.js installed on your system
- Basic understanding of command line/terminal

### Starting the Servers

1. **Start the TCP Server:**
   ```bash
   node tcp.js
   ```
   The TCP server will listen on port 8070.

2. **Start the UDP Server:**
   ```bash
   node udp.js
   ```
   The UDP server will listen on port 8081.

## 🧪 Testing the Connections

### Testing TCP Connection

You can test the TCP server using telnet or netcat:

```bash
# Using telnet
telnet localhost 8070

# Using netcat
nc localhost 8070
```

**Expected behavior:**
- You'll receive "Hello." immediately upon connection
- Any text you type will appear in the server console
- Connection remains active until you disconnect

### Testing UDP Connection

Test the UDP server using netcat:

```bash
# Send UDP message
echo "Hello UDP" | nc -u localhost 8081

# Interactive UDP session
nc -u localhost 8081
```

**Expected behavior:**
- Messages appear in server console with sender info
- No initial greeting message
- Each message is independent (no connection state)

### Creating Test Clients

#### TCP Client Example:
```javascript
const net = require('net');
const client = net.connect(8070, 'localhost');

client.on('connect', () => {
    console.log('Connected to TCP server');
    client.write('Hello from TCP client');
});

client.on('data', (data) => {
    console.log('Received:', data.toString());
});
```

#### UDP Client Example:
```javascript
const dgram = require('dgram');
const client = dgram.createSocket('udp4');

const message = Buffer.from('Hello from UDP client');
client.send(message, 8081, 'localhost', (err) => {
    if (err) console.error(err);
    else console.log('UDP message sent');
    client.close();
});
```

## 🔍 Key Differences Explained

### 1. Connection Management

**TCP:**
- Requires connection establishment before data transfer
- Maintains connection state throughout communication
- Proper connection termination required

**UDP:**
- No connection setup required
- Stateless communication
- No connection termination needed

### 2. Reliability

**TCP:**
- Guarantees delivery of all data
- Automatic retransmission of lost packets
- Error detection and correction

**UDP:**
- No guarantee of data delivery
- No retransmission mechanism
- Basic checksum for error detection only

### 3. Performance

**TCP:**
- Higher latency due to connection overhead
- More CPU and memory usage
- Suitable for applications where data integrity is crucial

**UDP:**
- Lower latency
- Minimal resource usage
- Suitable for real-time applications

## 🎯 When to Use Which Protocol

### Use TCP When:

- **Data integrity is critical**: File transfers, web browsing, email
- **Ordered delivery is important**: Database transactions, messaging apps
- **Reliability over speed**: Financial transactions, important notifications
- **Connection state is beneficial**: Session-based applications

**Examples:** HTTP/HTTPS, FTP, SMTP, SSH, Telnet

### Use UDP When:

- **Speed is more important than reliability**: Online gaming, live streaming
- **Real-time communication**: Video calls, voice chat
- **Simple request-response**: DNS lookups, SNMP
- **Broadcasting**: Live sports scores, stock prices

**Examples:** DNS, DHCP, streaming media, online games, VoIP

## 📖 Learning Resources

### Recommended Reading:
- [RFC 793 - TCP Specification](https://tools.ietf.org/html/rfc793)
- [RFC 768 - UDP Specification](https://tools.ietf.org/html/rfc768)
- [Computer Networking: A Top-Down Approach](https://www.amazon.com/Computer-Networking-Top-Down-Approach-7th/dp/0133594149)

### Online Resources:
- [MDN Web Docs - Network Protocols](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [Node.js Net Module Documentation](https://nodejs.org/api/net.html)
- [Node.js Dgram Module Documentation](https://nodejs.org/api/dgram.html)

### Tools for Network Analysis:
- **Wireshark**: Network protocol analyzer
- **netstat**: Display network connections
- **tcpdump**: Command-line packet analyzer

## 🤝 Contributing

This is an educational repository. Feel free to:
- Add more examples
- Improve documentation
- Suggest better explanations
- Report issues or inaccuracies

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Happy Learning! 🎓**

*Understanding TCP and UDP is fundamental to network programming and system design. These examples provide a hands-on way to explore the differences between these essential protocols.*
