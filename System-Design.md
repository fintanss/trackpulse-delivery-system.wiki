# TrackPulse - System Architecture & Data Flow

TrackPulse is an event-driven, real-time last-mile delivery management platform engineered to eliminate information asymmetry in local retail logistics. By replacing unstructured messaging channels with automated state transitions, role-based controls, and cryptographic handoff verification, TrackPulse establishes an end-to-end operational lifecycle.

---

## Architectural Topology

```text
+-----------------------------------------------------------------------------------+
|                                 CLIENT LAYER                                      |
|                                                                                   |
|   +--------------------+     +--------------------+     +---------------------+   |
|   |   Retailer Staff   |     |     Dispatcher     |     |     Field Rider     |   |
|   |   (Create Order)   |     |   (Assign Rider)   |     |   (Status Updates)  |   |
|   +---------+----------+     +---------+----------+     +----------+----------+   |
+-------------|--------------------------|---------------------------|--------------+
              |                          |                           |               
              | HTTP POST /deliveries    | HTTP POST /assign         | HTTP POST /status
              |                          |                           |               
+-------------v--------------------------v---------------------------v--------------+
|                                 SERVER LAYER                                      |
|                                                                                   |
|                         +------------------------------+                          |
|                         |      Node.js / Express       |                          |
|                         |    (REST API & Middleware)   |                          |
|                         +--------------+---------------+                          |
|                                        |                                          |
|                     +------------------+------------------+                       |
|                     |                                     |                       |
|                     v                                     v                       |
|         +-----------------------+             +-----------------------+           |
|         |    Socket.io Engine   |             |   MySQL Query Engine  |           |
|         |  (Event Broadcasting) |             |  (InnoDB / Locking)   |           |
|         +-----------+-----------+             +-----------+-----------+           |
+---------------------|-------------------------------------|-----------------------+
                      |                                     |                       |
                      | WebSocket Events                    | SQL Queries           |
                      v                                     v                       |
+---------------------------------+     +-------------------------------------------+
|      CONNECTED DASHBOARDS       |     |              DATABASE LAYER               |
|                                 |     |                                           |
|  Receives real-time updates     |     |  +-------------+     +-----------------+  |
|  via socket broadcast           |     |  |    users    |     |   deliveries    |  |
|  (`delivery:updated`)           |     |  +------+------+     +--------+--------+  |
|                                 |     |         |                     |           |
|                                 |     |         +----------+----------+           |
|                                 |     |                    |                      |
|                                 |     |         +----------v----------+           |
|                                 |     |         | delivery_status_logs|           |
|                                 |     |         +---------------------+           |
+---------------------------------+     +-------------------------------------------+
