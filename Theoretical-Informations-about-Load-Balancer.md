## Terminology

### Load Balancer

A load balancer is a **hardware or software appliance that balances traffic from multiple sources**, preventing one pathway from being overloaded. Load balancers can also redirect traffic in the event of a pathway failure. 

### IP Address

An IP address is **Internet Protocol address**, a unique *32-bit* number that identifies a computer or other device on a network. Traditional notation breaks the 32 bits into four *8-bit* (or *1-byte*) segments. Each byte is converted to a decimal number and the four are separated by periods (for example, `192.168.0.1`).

### Server

A server is a **computer program or a device that provides functionality for other programs or devices**, called *clients*. Servers can provide various functionalities, often called *services*, such as sharing data or resources among multiple clients or performing computation for a client.

### Packet

A packet, also known as *PDU*, is a **formatted unit of data carried by a packet-switched network**. A packet consists of control information and user data, which is also known as the payload. The control information provides data for delivering the payload, for example, source and destination network addresses (*IP*), codes, and sequencing information. 

## More Details

A load balancer refers to efficiently distributing incoming network traffic across a group of backend servers, also known as a server farm or server pool.  

A load balancer acts as the "traffic cop", sitting in front of your servers and routing client requests across all servers capable of fulfilling those requests in a manner that maximizes speed and capacity utilization and ensures that no one server is overworked, which could degrade performance. If a single server goes down, the load balancer redirects traffic to the remaining online servers. When a new server is added to the server group, the load balancer automatically starts to send requests to it.  

Load balancers are generally grouped into **two categories**: **Layer 4** and **Layer 7**. Layer 4 load balancers act upon data found in network and transport layer protocols (*IP*, *TCP*, *FTP*, *UDP*). Layer 7 load balancers distribute requests based upon data found in application layer protocols such as *HTTP*.

## Classification

A load balancer will follow **an algorithm to determine how requests are distributed** across the server farm.  There are plenty of options in this regard, ranging from the very simple to the very complex:

| Name                       | Description                                                                                                                                                                                                                                                |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Round Robin**            | Requests are distributed across the group of servers sequentially.                                                                                                                                                                                          |
| **Least Connections**      | A new request is sent to the server with the fewest current connections to clients. The relative computing capacity of each server is factored into determining which one has the least connections.                                                       |
| **Least Time**             | Sends requests to the server selected by a formula that combines the fastest response time and fewest active connections. Exclusive to NGINX Plus.                                                                                                         |
| **Least Bandwidth Method** | A relatively simple algorithm, the least bandwidth method looks for the server currently serving the least amount of traffic as measured in megabits per second (Mbps).                                                                                    |
| **Hashing Methods**        | Methods in this category make decisions based on a hash of various data from the incoming packet, including connection or header information, such as source / destination IP address, port number, URL or domain name, from the incoming packet.          |
| **Custom Load Method**     | The custom load method enables the load balancer to query the load on individual servers via SNMP. The administrator can define the server load of interest to query – CPU usage, memory, and response time – and then combine them to suit their requests. |