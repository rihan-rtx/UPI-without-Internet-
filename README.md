Code files yet to be Pushed

# UPI Offline Mesh — Distributed Deferred Payment Settlement Demo

## Overview

**UPI Offline Mesh** is a distributed systems and cybersecurity demonstration project that simulates how digital payments could travel through nearby devices even when internet connectivity is unavailable.

Imagine a crowded basement, railway tunnel, disaster zone, or underground event venue where mobile data is completely unavailable.

A sender initiates a UPI-style payment.
The payment packet is encrypted, forwarded device-to-device through a Bluetooth-style mesh network, and eventually reaches a bridge node that regains internet connectivity and uploads the transaction to the backend.

The backend then:

* verifies authenticity
* prevents duplicate settlement
* rejects tampered packets
* validates freshness
* settles the transaction exactly once

This project demonstrates:

* Distributed Systems
* Mesh Communication Concepts
* Hybrid Cryptography
* Concurrent Idempotency Handling
* Replay Protection
* Transaction Settlement Pipelines
* Real-Time Simulation
* Backend System Design

---

# Key Highlights

## Secure End-to-End Packet Routing

Transactions move through untrusted intermediary devices without exposing payment data.

## Exactly-Once Settlement

Even if multiple bridge nodes upload the same packet simultaneously, the backend guarantees that the payment is processed only once.

## Replay Attack Protection

Old or replayed packets are detected and rejected before settlement.

## Tamper Detection

Any modification to encrypted payloads immediately invalidates the packet.

## Full Interactive Dashboard

The entire mesh network can be simulated visually from the browser.

---

# Real-World Inspiration

This project is inspired by the challenges of enabling financial communication in environments with:

* zero connectivity
* disaster conditions
* underground infrastructure
* remote rural areas
* overloaded cellular networks

It demonstrates a concept called:

> Mesh-Routed Deferred Settlement

This is NOT real-time offline banking.
Instead, transactions are routed offline and settled later when connectivity becomes available.

---

# System Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    SENDER DEVICE (OFFLINE)                 │
│                                                             │
│ Payment Instruction                                         │
│ { sender, receiver, amount, nonce, timestamp }              │
│                                                             │
│              ↓ Hybrid Encryption                            │
│                                                             │
│ Mesh Packet { ciphertext, ttl, metadata }                  │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
                 Bluetooth-style Gossip
                        │
        ┌──────────┬──────────┬──────────┐
        ▼          ▼          ▼          ▼
    Device A   Device B   Device C   Bridge Node
                                              │
                                              ▼
                                     Internet Connectivity
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  SPRING BOOT BACKEND                       │
│                                                             │
│ 1. Ciphertext Hashing                                      │
│ 2. Idempotency Claim                                       │
│ 3. Hybrid Decryption                                       │
│ 4. Freshness Validation                                    │
│ 5. Transaction Settlement                                  │
│ 6. Ledger Recording                                        │
└─────────────────────────────────────────────────────────────┘
```

---

# Core Engineering Problems Solved

## 1. Untrusted Intermediate Devices

### Problem

Random nearby devices forward packets.
Those devices must not:

* read transaction data
* modify transaction data
* impersonate users

### Solution

Hybrid Encryption:

* RSA-OAEP for key exchange
* AES-256-GCM for payload encryption

Only the backend possesses the private key required for decryption.

AES-GCM additionally provides authenticated encryption.
If even one bit changes in the ciphertext, decryption fails.

---

## 2. Duplicate Settlement Problem

### Problem

Multiple bridge nodes may upload the same transaction simultaneously.
Without protection:

```text
₹500 payment could settle multiple times
```

### Solution

Atomic Idempotency Claiming

The backend computes:

```text
SHA-256(ciphertext)
```

The hash is claimed using an atomic compare-and-set operation:

```java
putIfAbsent(packetHash)
```

Only the first thread successfully claims the packet.
All duplicates are immediately rejected.

---

## 3. Replay Attacks

### Problem

An attacker may capture old encrypted packets and replay them later.

### Solution

Two-layer replay protection:

* signed timestamp validation
* unique nonce per transaction

Old packets are rejected.
Duplicate packet replays are detected through ciphertext hashing.

---

# Technology Stack

| Layer              | Technologies                |
| ------------------ | --------------------------- |
| Backend            | Spring Boot 3               |
| Language           | Java 17                     |
| Database           | H2 In-Memory Database       |
| Build Tool         | Maven                       |
| Cryptography       | RSA-OAEP + AES-256-GCM      |
| Concurrency        | ConcurrentHashMap           |
| Frontend           | HTML + JavaScript Dashboard |
| Testing            | JUnit                       |
| Architecture Style | Distributed Simulation      |

---

# Features

## Mesh Network Simulation

* Virtual devices
* Gossip-based forwarding
* TTL-controlled packet propagation
* Bridge-node simulation

## Secure Transaction Pipeline

* Hybrid encryption
* Packet hashing
* Tamper verification
* Freshness validation
* Settlement engine

## Dashboard Visualization

* Mesh state monitoring
* Packet propagation
* Account balances
* Transaction ledger
* Device packet counts

## Concurrent Safety

* Exactly-once settlement
* Duplicate prevention
* Thread-safe idempotency layer

## Testing Suite

* Encryption/decryption tests
* Concurrent duplicate delivery tests
* Tampering validation tests

---

# Project Workflow

## Step 1 — Compose Payment

The sender device creates:

```json
{
  "sender": "Alice",
  "receiver": "Bob",
  "amount": 500,
  "nonce": "UUID",
  "signedAt": 1730000000000
}
```

The payload is encrypted and wrapped into a mesh packet.

---

## Step 2 — Mesh Propagation

Devices broadcast packets to nearby devices.

Each hop:

* decreases TTL
* forwards encrypted payloads
* maintains packet integrity

---

## Step 3 — Bridge Upload

A bridge node regains internet access and uploads packets to:

```text
/api/bridge/ingest
```

---

## Step 4 — Backend Settlement Pipeline

The backend performs:

1. Ciphertext hashing
2. Idempotency claiming
3. Hybrid decryption
4. Freshness verification
5. Transaction settlement
6. Ledger persistence

---

# API Endpoints

| Method | Endpoint             | Description                   |
| ------ | -------------------- | ----------------------------- |
| GET    | `/`                  | Dashboard UI                  |
| GET    | `/api/accounts`      | Fetch accounts                |
| GET    | `/api/transactions`  | Fetch transaction ledger      |
| GET    | `/api/mesh/state`    | Current mesh state            |
| POST   | `/api/demo/send`     | Inject payment packet         |
| POST   | `/api/mesh/gossip`   | Run gossip round              |
| POST   | `/api/mesh/flush`    | Upload packets via bridge     |
| POST   | `/api/mesh/reset`    | Reset simulation              |
| POST   | `/api/bridge/ingest` | Production ingestion endpoint |

---

# Running the Project

## Prerequisites

* Java 17+
* Maven Wrapper

---

## Windows

```cmd
mvnw.cmd spring-boot:run
```

---

## Linux / macOS

```bash
./mvnw spring-boot:run
```

---

## Open Dashboard

```text
http://localhost:8080
```

---

# Running Tests

```cmd
mvnw.cmd test
```

Important test:

```text
IdempotencyConcurrencyTest
```

This test verifies:

* concurrent duplicate uploads
* exactly-once settlement
* thread-safe processing

---

# Folder Structure

```text
src/main/java/com/demo/upimesh/
│
├── controller/
├── crypto/
├── model/
├── service/
├── config/
└── UpiMeshApplication.java
```

---

# Production Improvements

This project is a simulation/demo system.

A production-grade implementation would replace:

| Demo Component     | Production Equivalent    |
| ------------------ | ------------------------ |
| H2 Database        | PostgreSQL / MySQL       |
| ConcurrentHashMap  | Redis SETNX              |
| Simulated Mesh     | BLE / WiFi Direct        |
| Generated RSA Keys | HSM / KMS                |
| No Authentication  | Mutual TLS               |
| Simulated Accounts | Real Banking Integration |

---

# Honest Limitations

## No Real Offline Balance Verification

The receiver cannot verify whether the sender actually has sufficient funds while offline.

## Double-Spending Risk

A malicious sender may initiate multiple conflicting offline payments.

## Simulated Mesh Network

This project simulates device propagation in software.
It does not implement real Bluetooth mesh communication.

## Delayed Settlement

Payments settle only after a bridge node regains internet connectivity.

---

# Educational Value

This project demonstrates important real-world engineering concepts including:

* distributed systems
* secure communication
* concurrency control
* idempotency handling
* authenticated encryption
* transaction pipelines
* replay protection
* backend architecture

It is designed as:

* a cybersecurity demonstration
* a distributed systems learning project
* a portfolio-quality backend engineering showcase

---

# Future Enhancements

Potential future improvements include:

* real BLE communication
* Android client implementation
* Redis-based distributed idempotency
* Kafka event streaming
* AI fraud detection
* blockchain-backed audit trails
* bridge-node authentication
* device reputation scoring
* geographic routing optimization

---

# Conclusion

UPI Offline Mesh demonstrates how secure financial packets can travel through disconnected environments using distributed forwarding and deferred settlement.

The project focuses heavily on:

* security
* reliability
* concurrent safety
* architectural design
* realistic backend engineering concepts

while honestly acknowledging the practical limitations of true offline digital payments.

---

# License

Educational / Demonstration Project.
Use freely for learning and experimentation.
