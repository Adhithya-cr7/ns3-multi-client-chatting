# Multi Client Chatting Simulation (ns-3)

> ns-3 simulation of Multi Client Chatting using connectionless (UDP) and connection-oriented (TCP) protocols, including server-side network performance calculations. 

**Computer Networks Lab — Lab Work 6: Multi Client Chatting with TCP and UDP**
 
**Submitted by:** Adithya Kumar T  
**Register Number:** 24BCE1588  

---

## 📝 Lab Task
* Perform Multi Client Chatting with TCP and UDP protocol. 
* Perform the network Performance measurements. 
* Get arguments from client, perform calculations from server and display the results in the client side. 

## 📁 Files Included
1. **`multi-udp.cc`** - Multi-Client Chatting using UDP. The server receives messages, calculates packet size and timestamp, and sends a unified response back to the clients. 
2. **`multi-tcp.cc`** - Multi-Client Chatting using TCP. Includes strict 3-way handshake connection management (`Listen()`, `Accept()`) and IPv4 global routing to handle multiple simultaneous client connections without crashing.

---

## 🚀 How to Run
Move the `.cc` files to the `scratch/` folder of your ns-3 directory, then run the simulations without the `.cc` extension:

```bash
# Run UDP Multi-Client Simulation
./ns3 run scratch/multi-udp

# Run TCP Multi-Client Simulation
./ns3 run scratch/multi-tcp
