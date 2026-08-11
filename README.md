# Microarchitectural Covert Channel for High-Accuracy Message and File Transfer

**Course Code:** CS773 – Computer Architecture for Performance and Security  
**Project / Assignment:** Programming Assignment 1  
**Year / Semester:** 2024-25 / Spring  
**Instructor:** Prof. Biswabandan Panda  
**Group Name:** Insecurity  
**Members:**
- Aritra Belel [24M0814]
- Ishan Gambhir [24M2104]
- Shoaib Ahamed [24M2102]

## 1. Introduction
This project explores microarchitectural covert channels — hidden communication mechanisms that exploit shared hardware resources to transfer information without explicit data exchange. We implemented and analyzed two different cache-based covert channels:
- **Flush+Reload (Cache Timing)**
- **Cache Occupancy (Cache Contention)**

We evaluated accuracy, bandwidth, and noise resilience, and combined the channels for high-accuracy message and file transfer in a restricted communication environment.

## 2. Task 2A — Flush+Reload Covert Channel

### Approach
- Implemented a cache timing–based covert channel exploiting the shared last-level cache (LLC).
- Sender and receiver communicate using shared memory based on timing differences between cache hits and misses.

### Steps
1. **Bit Stream Extraction:** Convert `msg.txt` into a binary bit stream.
2. **Synchronization:** Transmit predefined magic sequence `101010` to align sender and receiver.
3. **Transmission Encoding:**
   - Bit 1: Sender repeatedly accesses and flushes shared memory addresses.
   - Bit 0: Sender remains idle.
4. **Reception Decoding:**
   - Receiver measures access latency.
   - High latency ⇒ 1 (cache miss)
   - Low latency ⇒ 0 (cache hit)
5. **Chunking & Sync Recovery:** Data sent in chunks with sync sequences to recover from drift.
6. **Reconstruction:** Bits grouped into bytes to reconstruct the message.

### Results
- Accuracy: 97%
- Bandwidth: ~110 bps
- Trade-off: Longer slot duration improves accuracy but reduces bandwidth.

## 3. Task 2B — Cache Occupancy Covert Channel

### Approach
- Occupancy-based covert channel without shared memory.
- Exploits cache contention by thrashing LLC.

### Encoding Scheme (4-Level)
| Thrashing Level | Cache Usage | Encoding |
|-----------------|------------|---------|
| 0.00 (0%)       | None       | – (Idle) |
| 0.15 (15%)      | Low        | 00 |
| 0.40 (40%)      | Medium     | 01 |
| 0.60 (60%)      | High       | 10 |
| 1.00 (100%)     | Full       | 11 |

### Steps
1. **Calibration:** Measure execution times at different thrashing levels and train Decision Tree classifier.
2. **Transmission:** Sender modulates memory access patterns to match desired thrashing level.
3. **Reception:** Receiver measures execution times, classifies using ML model, decodes bit sequence.
4. **Message Reconstruction:** Convert bit stream to text.

### Results
- Accuracy: 100%
- Bandwidth: ~5 bps
- Observation: Higher encoding levels increase bandwidth but may increase classification errors.

## 4. Task 3 — Combined Covert Channel for File Transfer

### Approach
- Combined occupancy-based and Flush+Reload techniques.

#### Filename Transmission (Occupancy-Based)
- Sender transmits filename to receiver using calibrated occupancy thresholds.

#### File Transfer (Flush+Reload)
- Sender writes file contents (e.g., heart image) to shared memory.
- Receiver retrieves data via Flush+Reload.

### Rationale
- Occupancy channel: slower, memory-sharing–independent, suitable for control data.
- Flush+Reload: faster, accurate, suitable for large data transfer.

### Results
- Filename transfer: 100% accuracy
- File transfer: Perfect reconstruction, no corruption

## 5. Performance Summary
| Technique         | Accuracy | Bandwidth | Shared Memory Required |
|------------------|---------|----------|----------------------|
| Flush+Reload      | 97%     | 110 bps  | Yes                  |
| Cache Occupancy   | 100%    | 5 bps    | No                   |
| Combined Approach | 97%    | Mixed    | Partial              |

## 6. Conclusion
- Demonstrated two practical microarchitectural covert channels and a hybrid approach.
- **Flush+Reload:** high bandwidth, reasonable accuracy, requires shared memory.
- **Cache Occupancy:** works without shared memory, slower.
- **Hybrid approach:** optimizes control and bulk data transfer.
