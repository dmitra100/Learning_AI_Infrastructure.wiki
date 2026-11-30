Welcome to the Learning_AI_Infrastructure wiki!

If you can read OSPF states, you can read NCCL.

#NCCL #InfiniBand #Library behind #GPU Communication #NCCLvsOSPF States 

As shared in my previous posts, understanding NCCL in GPU-to-GPU communication is as important as understanding any routing protocol when you're troubleshooting a communication or throughput issue. NCCL decides the topology, which NICs are available, and how each GPU reaches the others, before a single byte of training data moves. And the industry has moved on: newer NCCL is topology-aware. Older NCCL assumed the fabric was always up, a link went down in the fabric and NCCL kept assuming it was up, kept sending traffic down a dead path, and throughput quietly dropped.

#My intent here is simple: explain NCCL the way a network engineer already thinks — as states, like OSPF.

##Note: no RFC defines this. This is my understanding, mapped to OSPF states — happy to get feedback from NVIDIA experts here.

1) Down — "No communicator" — ncclGetUniqueId(): one rank creates a unique ID for the job. No GPU knows about any other yet. Like no Hellos sent.

2) Init — "Hello" — ncclCommInitRank(): each GPU joins with that ID, its rank number and the total world size. The bootstrap connects everyone to the root over plain TCP sockets. Hellos going out.

3) 2-Way — "Everyone sees everyone" — bootstrap all-gather: every rank swaps addresses (IP, port, hostname) with every other rank. Now each GPU can reach all the others. Two-way communication confirmed.

4) ExStart — "Decide the shape" — NCCL works out the topology: which GPUs share NVLink, which need InfiniBand/RoCE, and builds the channels — rings or trees — that collectives will use. Like electing master/slave and DR/BDR before exchanging data.

5) Exchange — "Swap connection details" — ranks exchange transport info and open the real connections. For InfiniBand that means queue pairs moving through their own states: RESET → INIT → RTR → RTS. Like exchanging database descriptions.

6)Loading — "First data moves" — the first collective runs: data is split into chunks, the ring starts passing partial results around, and proxy threads start handling network send/receive in the background. Like pulling the missing LSAs.

7) Full — "Steady state" — the communicator is ready. Every all-reduce, broadcast or all-gather just runs on the rings already built. Full adjacency, traffic flows.
