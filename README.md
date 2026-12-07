# Link-State Routing Controller (Java 21)

A centralized routing controller for a small network. It accepts topology events over a line-delimited JSON/TCP protocol (`INIT`, `LINK_DOWN`, `LINK_UP`). On each event it recomputes shortest paths from every router with Dijkstra's algorithm, builds a first-hop forwarding table per router, and publishes all tables together as one immutable, numbered generation. Clients can `QUERY` routes or request a full `SNAPSHOT` at any time and never see a half-updated table.

Case study: **https://ssimran2053.github.io/projects/routing-controller.html**

## What I built vs. what was provided

This was Project 3 in CSC 138 (Computer Networks). The course supplied the server, wire protocol, graph, and Dijkstra solver, and I implemented the two classes the starter marks as student work.

| Part | Author |
|---|---|
| `RoutingController.handle`: event ordering, validation order, recomputing all routers, generation numbering, atomic publication, and timing audit | **Me** |
| `ForwardingTableBuilder.build`: converting a predecessor tree into `{destination → first hop, cost}` entries, including the self-route and unreachable entries | **Me** |
| TCP server and framing, JSON parser, `TopologyGraph`, `DijkstraSolver`, `ForwardingStore`, and records | Provided starter |
| `ForwardingTests.java`, `TopologySimulator.py` | Provided tests |

## Requirements

- Java 21 or newer
- Python 3 (for the end-to-end simulator)

## Build and test

```bash
git clone https://github.com/ssimran2053/link-state-routing-controller.git
cd link-state-routing-controller

# Unit tests for the forwarding-table builder
javac --release 21 cpe.java ForwardingTests.java
java ForwardingTests

# End-to-end: start the controller, then drive it with the simulator
java --source 21 cpe.java 8080 &
python3 TopologySimulator.py --port 8080
```

## Sample output

```
PASS  self route
PASS  direct neighbor
PASS  multi-hop route
PASS  unreachable destination
PASS  complete table
PASS  selected equal-cost predecessor tree
PASS  large path cost
PASS  unmodifiable result
PASS  rebuild without obsolete routes
9/9 cases passed

PASS  initial tables (generation 1)
PASS  generation 2: R4-R5 down
PASS  generation 3: R2-R3 down
PASS  generation 4: R5-R4 up
PASS  generation 5: R2-R3 up
PASS  generation 6: R2-R3 up
PASS  generation 7: R4-R5 up
PASS  rejection preserves installed state
TCP baseline, failure, partition, recovery, rejection, and framing: PASS
```

The controller writes one audit record per event to stderr:

```json
{"type":"ACK","id":"event-2","eventType":"LINK_DOWN","generation":2,"acceptedNanos":118028403156,"computeStartedNanos":118028500168,"computeFinishedNanos":118028774758,"publishedNanos":118028820913,"elapsedNanos":417757}
```

## Protocol (one JSON object per line)

```
→ {"id":"init","type":"INIT","nodes":["R1","R2"],"links":[{"a":"R1","b":"R2","cost":10}]}
← {"type":"ACK","id":"init","eventType":"INIT","generation":1,...}
→ {"id":"q1","type":"QUERY","queries":[{"from":"R1","to":"R2"}]}
← {"type":"ROUTES","id":"q1","generation":1,"routes":[...]}
→ {"id":"s1","type":"SNAPSHOT"}
← {"type":"SNAPSHOT","id":"s1","generation":1,"tables":{...}}
```

Invalid messages get `{"type":"ERROR",...}`, and the installed routes stay as they were.
