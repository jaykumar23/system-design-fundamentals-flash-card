# 🚀 System Design Fundamentals – Quick Revision Cheat Sheet

This document is a **compressed revision sheet** of all major system design topics covered in this session. Use it for quick revision before interviews.

---

# 1. Client–Server Architecture

* Client sends request → Server processes → Response returned
* Stateless communication over network
* Server handles business logic + data

---

# 2. IP Address

* Unique identifier for devices on network
* IPv4 (32-bit), IPv6 (128-bit)
* Used for routing data across internet

---

# 3. What happens when you hit a URL

1. DNS resolves domain → IP
2. TCP connection established (3-way handshake)
3. HTTP request sent
4. Server processes request
5. Response returned

---

# 4. DNS

* Maps domain → IP address
* Works like phonebook of internet

---

# 5. TCP Handshake

1. SYN
2. SYN-ACK
3. ACK

Establishes reliable connection

---

# 6. Proxy vs Reverse Proxy

## Proxy

* Acts on behalf of client
* Used for anonymity, filtering

## Reverse Proxy

* Acts on behalf of server
* Used for load balancing, caching

---

# 7. Latency

* Time taken for request → response
* Lower latency = faster system

---

# 8. HTTP / HTTPS

* HTTP: application protocol
* HTTPS: HTTP + TLS encryption
* Runs over TCP

---

# 9. APIs

* Interface for communication between systems
* Types: REST, GraphQL, gRPC

---

# 10. REST API

* Resource-based architecture
* Uses HTTP methods (GET, POST, PUT, DELETE)
* Stateless

---

# 11. GraphQL

* Client specifies exact data needed
* Solves over-fetching/under-fetching

---

# 12. Databases

* SQL → structured, relational
* NoSQL → flexible schema, scalable

---

# 13. SQL vs NoSQL

## SQL

* ACID compliant
* Strong consistency

## NoSQL

* High scalability
* Eventual consistency

---

# 14. Scaling

## Vertical Scaling

* Increase machine power

## Horizontal Scaling

* Add more machines

---

# 15. Database Indexing

* Improves query speed
* Like book index
* Tradeoff: slower writes

---

# 16. Replication

* Copy data across multiple servers
* Improves availability

# 17. Sharding

* Splitting data across multiple DBs
* Improves scalability

---

# 18. Caching

* Store frequently used data in fast storage
* Reduces DB load

Types:

* Browser cache
* CDN
* Redis

---

# 19. Normalization vs Denormalization

## Normalization

* Reduce redundancy

## Denormalization

* Improve read performance

---

# 20. CAP Theorem

* Consistency
* Availability
* Partition tolerance

Only 2 can be fully achieved in distributed systems

---

# 21. Blob Storage

* Stores large unstructured data
* Example: images, videos

---

# 22. CDN

* Cache content closer to users
* Reduces latency

---

# 23. WebSockets

* Persistent connection
* Full-duplex communication
* Used for real-time apps

---

# 24. Socket.IO

* Built on WebSockets
* Adds fallback + reconnection + events

---

# 25. Microservices

* System split into small services
* Independent deployment
* Communicate via APIs or messaging

---

# 26. Sync vs Async Communication

## Sync

* HTTP, gRPC
* Wait for response

## Async

* Kafka, RabbitMQ
* Event-driven

---

# 27. HTTP

* Protocol for client-server communication
* Stateless
* Runs on TCP

---

# 28. HTTP vs REST

* HTTP = protocol
* REST = architecture using HTTP

---

# 29. gRPC

* High-performance RPC framework
* Uses HTTP/2
* Uses Protobuf

---

# 30. HTTP/2

* Multiplexing
* Binary protocol
* Header compression
* Faster than HTTP/1.1

---

# 31. Messaging Queues

* Async communication system
* Producer → Queue → Consumer

Examples:

* Kafka
* RabbitMQ

---

# 32. Kafka vs RabbitMQ

## Kafka

* Event streaming
* High throughput
* Replay messages

## RabbitMQ

* Task queue
* Low latency
* Message removed after consumption

---

# 33. Rate Limiting

* Limits number of requests per user/time
* Prevents abuse

Algorithms:

* Token Bucket
* Sliding Window
* Fixed Window

---

# 34. API Gateway vs Load Balancer

## Load Balancer

* Distributes traffic across servers

## API Gateway

* Authentication
* Routing
* Rate limiting
* Caching

---

# 35. Idempotency

* Same operation → same result even if repeated
* Prevents duplicate actions

Used in payments, APIs

---

# 🚀 FINAL MENTAL MODEL

System Design =

* Networking (HTTP, TCP, DNS)
* Storage (DB, caching)
* Scaling (load balancing, sharding)
* Communication (sync/async)
* Reliability (rate limit, idempotency)

---

# 💡 HOW TO REVISE

1. Read once daily (5–10 min)
2. Practice system design problems
3. Map every system to these building blocks
