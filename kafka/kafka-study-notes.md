# Kafka study notes

> Kafka is a distributed, durable, replayable append-only event log. Producers append records; consumers read them at their own pace.

```mermaid
flowchart LR
  P[Producer] -->|key → partition| T
  subgraph Kafka cluster
    T[Topic: orders]
    T --> P0[Partition 0\n0 → 1 → 2]
    T --> P1[Partition 1\n0 → 1 → 2]
    P0 -. replicated .-> B2[Broker 2]
    P0 -. replicated .-> B3[Broker 3]
  end
  P0 --> C1[Consumer A\nGroup: billing]
  P1 --> C2[Consumer B\nGroup: billing]
  T --> C3[Consumer C\nGroup: analytics]
```

## Core model

| Term | Remember it as | Crucial fact |
|---|---|---|
| **Topic** | Named stream / log | E.g. `orders`; divided into partitions. |
| **Record** | One immutable event | `key`, `value`, timestamp, headers. |
| **Partition** | Ordered lane | Order is guaranteed **only within one partition**. |
| **Offset** | Record address within a partition | `0, 1, 2…`; unique only inside its partition. |
| **Broker** | Kafka server | Stores partition replicas and serves reads/writes. |
| **Producer** | Writer | Keyed records consistently map to a partition, preserving that key’s order. |
| **Consumer** | Reader | Pulls records and tracks its position. |
| **Consumer group** | One logical subscriber, possibly many workers | A partition is assigned to **at most one consumer in a group**. |

`topic = highway`, `partition = lane`, `offset = lane mile-marker`, `consumer group = delivery company`.

## Partitions, groups, and offsets

```mermaid
flowchart TB
  subgraph TOPIC[Topic: payments — 3 partitions]
    A[P0: 0 1 2 3 4]
    B[P1: 0 1 2 3 4]
    C[P2: 0 1 2 3 4]
  end
  subgraph G1[Group: fraud]
    F1[consumer-1\nP0, P1]
    F2[consumer-2\nP2]
  end
  subgraph G2[Group: warehouse]
    W1[consumer-1\nP0, P1, P2]
  end
  A --> F1 & W1
  B --> F1 & W1
  C --> F2 & W1
```

- Consumers with the same `group.id` share partitions. One group member reads each partition.
- Different `group.id` values let separate groups consume the same topic independently.
- A consumer may be assigned zero, one, or many partitions. Within one group, each partition has one assigned consumer at a time.
- When a group has more consumers than partitions, the surplus consumers are idle for that topic.
- The committed offset is the next record that group will read from the partition. Commit after successful processing for at-least-once behavior.
- A rebalance moves assignments after membership or partition changes. Make processing idempotent and keep commit boundaries clear.

## Replication and durability

```mermaid
flowchart LR
  PR[Producer] -->|acks=all| L[Leader replica\nBroker 1]
  L --> F1[Follower / ISR\nBroker 2]
  L --> F2[Follower / ISR\nBroker 3]
  F1 --> L
  F2 --> L
  L -->|ack after durability rule| PR
```

- Each partition has one leader, which serves client reads and writes, and zero or more followers.
- Replication factor (RF) is the number of copies per partition. A common durable baseline is `RF=3`.
- The ISR contains replicas sufficiently caught up with the leader.
- A common durable setting is `acks=all` + `min.insync.replicas=2` + `RF=3`. If too few replicas are in sync, Kafka rejects the write.
- Replication improves availability and durability. It does not create global ordering.

## Delivery semantics

| Semantics | Failure trade-off | Typical mechanics |
|---|---|---|
| **At-most-once** | Can lose records; no redelivery | Commit offset **before** processing / avoid retrying. |
| **At-least-once** | No intended loss; duplicates possible | Process, then commit; retry on uncertainty. **Default practical pattern.** |
| **Exactly-once (Kafka-to-Kafka)** | Output + consumed offset commit atomically | Idempotent/transactional producer + consumer `read_committed`; Kafka Streams is the simplest path. |

Exactly-once has a boundary. Writing to an external database or API needs that system's transaction, idempotency key, or deduplication support.

## Runtime behavior and internals

### When do partitions move between consumers?

**They are not reassigned continuously.** A consumer can hold several partitions for as long as its group membership and subscription remain stable. Kafka rebalances when a member joins, leaves, or fails; a subscription changes; or a subscribed topic gains/loses partitions. With `subscribe(...)`, Kafka manages this automatically. With manual `assign(...)`, there is no group coordination or automatic failover reassignment. [Consumer API](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

```mermaid
sequenceDiagram
  participant C1 as consumer-1
  participant C2 as consumer-2
  participant G as group coordinator
  Note over C1,C2: 4 partitions: C1 owns P0,P1; C2 owns P2,P3
  participant C3 as consumer-3
  C3->>G: join group
  G->>C1: revoke partitions that move
  G->>C2: revoke partitions that move
  G->>C1: assign P0,P1
  G->>C2: assign P2
  G->>C3: assign P3
  Note over C1,C3: Each partition has one owner in this group
```

- During reassignment, finish or safely abandon in-flight work, commit the appropriate offset, then release revoked partitions. A crash between processing and offset commit can replay records.
- Cooperative/incremental rebalancing moves only partitions that need to move; Kafka 4's newer consumer protocol is designed to avoid the old global synchronization barrier. [Kafka 4 consumer rebalance protocol](https://kafka.apache.org/44/operations/consumer-rebalance-protocol/)
- **Do not confuse this with broker replica reassignment.** Consumer rebalancing moves *who processes a partition*. Replica reassignment moves *where a partition is stored*.

### Producer acknowledgement vs. consumer delivery semantics

| Question | Producer `acks` | Consumer delivery semantics |
|---|---|---|
| What does it answer? | "When may the producer treat this write as accepted?" | "How often can my application process a record after failures?" |
| Main controls | `acks`, replication, ISR, `min.insync.replicas` | Offset-commit timing, retries, idempotent side effects, transactions |
| `acks=0` | Producer does not wait for a broker response | Says nothing about consumer duplicates or loss |
| `acks=1` | Leader acknowledged the write | Still separate from consumer processing semantics |
| `acks=all` | All in-sync replicas acknowledged; use with `min.insync.replicas` | Still does not make an external database/API side effect exactly once |

`acks=all` strengthens **write durability**. At-least-once, at-most-once, and exactly-once describe **processing behavior across failures**. A durable record can still be processed twice if the consumer succeeds, then crashes before committing its offset.

### How Kafka stores a partition

Kafka stores each partition as an ordered log on disk, split into segment files. New records append to the active segment; old segments are retained, deleted by policy, or compacted. Offset and time indexes let Kafka find the relevant file position without scanning from the start.

```mermaid
flowchart LR
  R[Producer batch] --> L[Partition leader]
  subgraph D[Broker disk: topic-0]
    S1[000...000.log\nolder segment]
    I1[.index / .timeindex]
    S2[000...500.log\nactive segment]
    I2[.index / .timeindex]
  end
  L --> S2
  C[Consumer fetch at offset 512] --> I2 --> S2
  S1 --- I1
  S2 --- I2
```

- Records are appended sequentially. Sequential disk I/O and a stable binary record format avoid expensive per-message rewriting.
- The operating system's **page cache** keeps hot log data in memory. Consumers that are near the log end often read from cache instead of disk.
- Kafka can use `sendfile` on eligible plaintext reads: the kernel transfers cached file data to the network socket without copying it through Kafka's user-space buffers. TLS prevents this particular `sendfile` path.
- **Memory-mapped files are not the whole story.** Kafka memory-maps its offset/index files for fast lookup; the high-volume log data benefits mainly from sequential I/O and the OS page cache.

### Why Kafka can be fast

| Mechanism | What it reduces | Important limit |
|---|---|---|
| Append-only partition logs | Random writes and in-place updates | Great throughput, not arbitrary record mutation |
| Producer batching and compression | Requests, syscalls, bytes on the wire | Larger batches can add `linger.ms` latency |
| Shared record format and zero-copy reads | User-space copies and serialization work | `sendfile` does not apply to TLS reads |
| Page cache | Disk reads for hot data | Cold reads still need storage I/O |
| Partitions across brokers | Single-node and single-consumer bottlenecks | Ordering stays per partition |
| Direct producer-to-leader routing | Extra routing hops | Metadata must stay current |

The useful summary is **batched sequential I/O plus partition-level parallelism**. Replication, strong acknowledgements, compression, and remote consumers can trade some latency or CPU for durability, bandwidth savings, or availability. [Kafka design: performance](https://kafka.apache.org/44/design/design/)

### Log compaction: retain the latest value per key

Compaction is for state-like topics, such as `customer-profile` or `account-balance`. Kafka keeps at least the latest record for each key in a partition, while preserving order and offsets. It does not turn the topic into a mutable database row store.

```mermaid
flowchart LR
  subgraph Before[Before compaction]
    A1[0: A=old] --> B1[1: B=blue] --> A2[2: A=new] --> C1[3: C=gold]
  end
  subgraph After[After compaction]
    B2[1: B=blue] --> A3[2: A=new] --> C2[3: C=gold]
  end
  Before --> After
```

- A background log cleaner rewrites eligible old segments and removes records superseded by a later record with the same key. It does not block reads.
- A tombstone (`key`, `null` value) represents deletion. It remains long enough for consumers to see it, then may be removed after `delete.retention.ms`.
- Offsets never change, so a compacted log can have gaps. A consumer reading from the beginning still sees the final retained value for each key, provided it handles tombstones and retention correctly.
- Set `cleanup.policy=compact` for compaction; `compact,delete` combines compaction with time/size-based deletion. [Kafka design: log compaction](https://kafka.apache.org/44/design/design/)

## Kafka and a traditional message queue

| Dimension | Kafka | Traditional message queue (e.g. task queue) |
|---|---|---|
| Core abstraction | Retained partitioned log | Messages are commonly removed/acknowledged after handling |
| Consumption | Consumers pull; position is offset | Broker delivers / queue tracks ack state |
| Replay | Native: reset/read offsets while retained | Usually limited or needs separate dead-letter/archive pattern |
| Fan-out + work sharing | Both via consumer groups | Often separate queue vs. pub/sub constructs |
| Ordering | Per partition; scalable via keyed lanes | Often queue order weakens with parallel consumers |
| Best fit | Event streams, audit trail, integration, analytics, stream processing | Commands/tasks, request buffering, per-message routing/workflows |

Use Kafka when event history, replay, independent consumers, or sustained throughput matter.  
Use a task queue when the unit is "do this job once," complex routing or priority is central, and replayable history is not the point. The two often coexist.

## Rules to remember

1. A key determines ordering: the same key maps to the same partition, preserving its relative order.
2. More partitions add parallelism. They do not add ordering. A group's parallelism is capped by its partition count.
3. Offsets belong to a consumer group and partition, not to a topic globally.
4. Retention does not depend on consumption. Reading a record does not delete it.
5. Consumers should be idempotent because at-least-once delivery can create duplicates.
6. State the exactly-once boundary: Kafka input to Kafka output, a database, or an external API.

## Top 10 questions and answers

1. **Why is Kafka not just a queue?**  
   It retains a log for a configured period; each group stores an offset, so multiple groups can independently consume or replay the same events.

2. **What guarantees ordering in Kafka?**  
   A partition guarantees order as records are appended/read. Use the same key (for example, `customerId`) to keep that entity on one partition. There is no cross-partition total order.

3. **How do consumer groups give both queue and pub/sub behavior?**  
   Members sharing one group divide partitions (queue-like); distinct groups each receive the stream (pub/sub-like).

4. **Why can adding a consumer fail to improve throughput?**  
   A group cannot actively use more consumers than partitions. With 3 partitions, a fourth consumer has no assignment for that topic.

5. **Does each consumer connect to only one partition?**  
   No. A consumer can read multiple assigned partitions. The constraint runs the other direction: within one consumer group, a given partition is assigned to only one consumer at a time. Example: 6 partitions and 2 consumers commonly means 3 partitions per consumer.

6. **What is the difference between current position and committed offset?**  
   Position is what the running consumer has fetched/processed; committed offset is the durable restart point for the group.

7. **When does at-least-once create duplicates?**  
   If processing succeeds but the consumer crashes before committing its offset, it rereads the record after restart. Deduplicate or make the effect idempotent.

8. **What does `acks=all` actually protect?**  
   The producer waits for all in-sync replicas to acknowledge; combined with `min.insync.replicas`, it rejects writes when the requested durability level cannot be met.

9. **Leader vs. follower replica?**  
   The leader serves partition traffic; followers copy it. If the leader fails, an eligible replica can become leader.

10. **How do I get exactly-once processing?**  
    For Kafka→Kafka, atomically write output records and consumed offsets with producer transactions; downstream consumers use `read_committed`. For external effects, also use an idempotency/transactional design there.


## 30-second revision

```text
Topic = partitioned retained log
Partition = ordered + parallel unit
Offset = group’s restart cursor per partition
Broker = server hosting replicas
RF/ISR/acks = durability controls
Same group = share work; different groups = fan out
Process → commit = at-least-once (handle duplicates)
```

## Sources

- [Apache Kafka Introduction: topics, partitions, offsets, consumer groups, and messaging](https://kafka.apache.org/20/documentation/)
- [Apache Kafka Design: delivery semantics, idempotence, and transactions](https://kafka.apache.org/40/design/design/)
- [Apache Kafka broker configuration: `min.insync.replicas` and `acks=all`](https://kafka.apache.org/43/configuration/broker-configs/)
- [Apache Kafka Consumer API: group assignment and rebalancing](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
